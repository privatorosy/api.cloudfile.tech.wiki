# Get file informations
## Public file
```bash
curl localhost:8000/info/{id}
```
## Private file
```bash
curl -H "ApiKey: xxxxx" localhost:8000/info/{id}
```