# Set AKS context
az aks get-credentials --resource-group rg-aks-laravel-prod --name gradestar-aks-cluster



# Check whether issuer is ready
kubectl get clusterissuer,issuer -A
kubectl describe clusterissuer <issuer-name>

# Check cert resource
kubectl get certificate -n default
kubectl describe certificate <cert-name> -n default

# Track cert request
kubectl get certificaterequest -n default
kubectl describe certificaterequest <cr-name> -n default

# Get order
kubectl get challenge -n default
kubectl describe challenge <challenge-name> -n default

# Inspect contoller Logs
kubectl logs -n cert-manager deployment/cert-manager --tail=100
kubectl logs -n cert-manager deployment/cert-manager-webhook --tail=50




1. DNS and load balancer


kubectl get svc -n default ingress-nginx-controller -o wide   # EXTERNAL-IP must exist (not <pending>)
nslookup cloud.gradestarsolutions.com                          # if Cloudflare proxy is on you'll see CF IPs, not yours
curl -sv --resolve cloud.gradestarsolutions.com:443:<EXTERNAL-IP> https://cloud.gradestarsolutions.com -o /dev/null   # bypass Cloudflare
kubectl describe svc ingress-nginx-controller -n default | tail -20   # LB provisioning events/errors

2. ingress-nginx controller


kubectl get pods -n default -l app.kubernetes.io/name=ingress-nginx
kubectl logs -n default deploy/ingress-nginx-controller --tail=100     # access log + config reload errors
kubectl exec -n default deploy/ingress-nginx-controller -- nginx -T | grep -A5 "server_name cloud"   # the nginx config generated from your Ingress
kubectl get ingressclass                                               # "nginx" must exist

3. Ingress rule


kubectl get ingress -A                       # ADDRESS column filled = the controller picked it up
kubectl describe ingress gradestar-ingress   # rules, backends, TLS secret, events

4. Service → pods


kubectl get endpointslices -l kubernetes.io/service-name=gradestar-app-service   # empty = selector doesn't match or pods aren't Ready
kubectl port-forward svc/gradestar-app-service 8080:80                           # test the app with ingress taken out of the path
curl -I http://localhost:8080

5. The pod


kubectl get pods -l app=gradestar -o wide
kubectl describe pod -l app=gradestar | tail -30         # Events: scheduling, image pull, mount failures
kubectl logs deploy/gradestar-app -c code-provider       # init container
kubectl logs deploy/gradestar-app -c nginx --tail=50
kubectl logs deploy/gradestar-app -c php --tail=50
kubectl logs deploy/gradestar-app -c php --previous      # logs from before the last crash/restart
kubectl top pod -l app=gradestar --containers            # CPU/memory per container

6. cert-manager, following the chain in the second diagram:


kubectl get clusterissuer letsencrypt-prod                 # READY=True means the ACME account is registered
kubectl get certificate,certificaterequest,order,challenge -A
kubectl describe certificate gradestar-tls-cert            # if READY=False, the reason is in Events
kubectl describe challenge -A                              # the usual culprit: "wrong status code 404" or a timeout
kubectl logs -n cert-manager deploy/cert-manager --tail=50
kubectl get secret gradestar-tls-cert -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -subject -issuer -dates

7. Secrets (Key Vault through CSI)


kubectl get secretproviderclass gradestar-kv -o yaml | grep -E "keyvaultName|clientID"
kubectl get secretproviderclasspodstatus -A
kubectl get secret gradestar-secrets                          # only exists while a pod mounts the volume
kubectl logs -n kube-system -l app=secrets-store-csi-driver -c secrets-store --tail=30
kubectl exec deploy/gradestar-app -c php -- ls /mnt/secrets   # file names only, never cat them

8. Storage


kubectl get pvc gradestar-storage-pvc        # STATUS must be Bound
kubectl describe pvc gradestar-storage-pvc   # provisioning errors from azurefile-csi

9. Monitoring


kubectl get pods -n monitoring
kubectl get podmonitor -A --show-labels                       # needs the release=monitoring label
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090
# open http://localhost:9090/targets and check the ingress-nginx target is UP

10. Database and registry (both from inside the cluster)


kubectl exec deploy/gradestar-app -c php -- php artisan migrate:status        # proves network, TLS and credentials together
kubectl get events --sort-by=.lastTimestamp | grep -iE "pull|backoff|failed" # ACR pull problems
