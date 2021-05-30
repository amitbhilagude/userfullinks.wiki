1. Install Docker Desktop
   1. Enable the Kubernetes option. It will start installing all respective dependencies and Docker and Kubernetes Status will become Green with running state.
2. Enable UI Dashboard locally
   1. Install Dashboard
      1. kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.1.0/aio/deploy/recommended.yaml
   2. UI Dashboard is secured and it will require a token to access. The new user will be created into Kubernetes and get that token for that user.Create a Sample User Account that can Access the Dashboard via Token
      1. kubectl apply -f https://gist.githubusercontent.com/dahlsailrunner/bbd453f3bb6259b66c08a70d0908283f/raw/5727723217e2df4b65d8933adf04d009cfb0fe3f/local-dashboard-account.yml
   3. Grab the Token for the Sample User
      1. $(kubectl -n kubernetes-dashboard get secret | sls admin-user | ForEach-Object { $_ -Split '\s+' } | Select -First 1)
   4. Enable Access to the Dashboard Service
      1. start kubectl proxy
   5. Explore the Dashboard
      1. http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
   