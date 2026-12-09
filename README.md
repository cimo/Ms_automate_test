# Ms_automate_test
Microservice automate test.

Depend on "Ms_cronjob" (use "ms_cronjob-volume" to share the certificate).

It's possible to use a custom certificate instead of self‑signed.
Just add it to the "/certificate/custom/" folder and change the env variable before build the container.

## Info:
- Cross platform (Windows, Linux)
- WSLg for WSL2 (Run linux GUI app directly in windows) with full nvidia GPU host support.
- Playwright

## Trust proxy
For forward the ip of the user, when this microservice is called from a proxy or from another service, add the ip of the machine that connects directly to the microservice to "MS_AT_TRUST_PROXY" in "env/local.env":
```
MS_AT_TRUST_PROXY='loopback,x.x.x.x'
```

## Installation
1. For build and up write on host terminal:
```
bash docker/container_execute.sh "local" "build-up"
```

2. Just for up write on host terminal:
```
bash docker/container_execute.sh "local" "up"
```

## Reset
1. Delete this from the root:
    - .cache
    - .local
    - .npm
    - .pki
    - .venv
    - dist
    - node_modules
    - package-lock.json

2. Follow the "Installation" instructions.

## Url
1. Write on the browser url:

    - https://localhost:1044/info
    - https://localhost:1044/login
    - https://localhost:1044/logout

## Gui
1. For execute "Playwright" GUI test (execute test with debug) write on container terminal:
```
bash script/playwright.sh "test"
```

2. For execute "Playwright" GUI codegen (recording and generate test directly in the browser) write on container terminal:
```
bash script/playwright.sh "codegen"
```
