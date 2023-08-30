T9k landing-page is configured with a k8s config map. To change the layout and texts/links on the page, simply edit it.

```bash
# kubeconfig with suitable privileges required
kubectl -n t9k-system edit cm t9k-global

# restart the deploy
kubectl -n t9k-system rollout restart deploy/landing-page-web

# optionally, watch for the status changes
kubectl -n t9k-system get deploy/landing-page-web -o wide  -w
```

User may need to clear browser cache to see the new version of the page.