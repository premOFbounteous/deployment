load('ext://nerdctl', 'nerdctl_build')


nerdctl_build(
   ref='frontend',
   context='./frontend-app',
   dockerfile='./frontend-app/Dockerfile'
)


# Apply Kubernetes manifests
k8s_yaml(helm("./charts/frontend"))

k8s_resource("frontend", port_forwards=5173)
