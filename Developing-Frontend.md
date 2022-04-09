## Preview Deployment

Frontend will be deployed to public web per each development stage.

* `main` branch: https://qfi-staging.vercel.app
* `dev` branch: https://qfi-dev.vercel.app

_Note: It is yet inactive and will activated when V0.0.2 released._


Any submitted PR contains changes to `packages/app`, `packages/hooks`, `packages/ui` will generate preview URL with its own domain:
```
qfi-git-branch-quadratic-funding.vercel.app
```

#### Manage Deployment Setting

Management dashboard is https://vercel.com/quadratic-funding/qfi. To access this page, relevant permission should be granted.