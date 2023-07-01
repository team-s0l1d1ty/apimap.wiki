# Installation
Install Dependencies
```
pip install pyyaml requests argparse
```

# Envisioned Usage
## To Execute Test
Step 1 : generate YAML template 

``` 
python apimap.py gen swg bola {/path/to/openapi specs}
```

Step 2 : generate authentication token

```
python apimap.py gen auth jwt 
```

Step 3 : generate jwt token based on auth yaml

```
python apimap.py req auth {path/to/auth.yaml} {dest/path/auth_token}
```

Step 4 : Executing the test 

```
python apimap.py req {path to req testing template} {path to auth_token} {output folder}
```

## To get an Inventory based on openAPI specs or postman collection
```
# for swagger doc
python apimap.py gen swg inv {path to specs}
``` 

# Template Writing
Template conforms to all the parameters used in `requests.request()`. Shown below are sample `GET` requests.
On top of that we have also handled `allow_redirects`, `proxies` and `verify`.

## Sending GET requests
```
requests:
  - url: https://github.com
    method: GET

  - url: https://google.com
    method: GET
```

## Sending Proxied requests
```
requests:
  - url: https://github.com
    method: GET
    verify: false
    proxies:
      http: http://proxy_url_or_ip:8080
      https: http://proxy_url_or_ip:8080

  - url: https://google.com
    method: GET
    verify: false
    proxies:
      http: http://proxy_url_or_ip:8080
      https: http://proxy_url_or_ip:8080
```

Shown below are sample `GET` requests with response checks. Currently, we are able to check for `status_code`, `headers` and `text`. 

## Sending GET requests with response checks
```
requests:
  - url: https://github.com
    method: GET
    response_checks:
      - status_code: 200
      - headers:
          - name: Content-Type
            value: text/html
      - text:
          - pattern: random strings
          - pattern: GitHub

  - url: https://google.com
    method: GET
    response_checks:
      - status_code: 200
      - headers:
          - name: Content-Type
            value: text/html
      - text:
          - pattern: Google
          - pattern: Search
```

## Sending GET POST PUT DELETE PATCH
```
name: basic template with POST GET PUT DELETE

description: to test if we can do POST GET PUT DELETE request methods. 

requests:
  - url: http://postman-echo.com/get
    method: GET
    params:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/post
    method: GET
    params:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/post
    method: POST
    data:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/post
    method: POST
    params:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/get
    method: POST
    headers:
      Content-Type: application/json
    json:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/put
    method: PUT
    data:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/put
    method: PUT
    params:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/get
    method: PUT
    headers:
      Content-Type: application/json
    json:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/delete
    method: DELETE
    data:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/delete
    method: DELETE
    params:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/get
    method: DELETE
    headers:
      Content-Type: application/json
    json:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/patch
    method: PATCH
    data:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/patch
    method: PATCH
    params:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub

  - url: http://postman-echo.com/get
    method: DELETE
    headers:
      Content-Type: application/json
    json:
      dummy1: apimap_rocks
      dummy2: apimap_rocks2
    response_checks:
      - status_code: 200
      - text:
          - pattern: apimap_rocks
          - pattern: GitHub
```