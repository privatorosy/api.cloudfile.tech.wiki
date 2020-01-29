You can upload files to a private cloud if you add an ApiKey in the request header. The private cloud adds a layer of security for your filesystem.
## Usages
### Upload
```bash
curl \
  -H "ApiKey: xxxxx" \
  -F "file=@/home/user1/Desktop/image1.jpg" \
  localhost:8000/upload
```
### Files list
```bash
curl \
  -H "ApiKey: xxxxx" \
  localhost:8000/
```

### File informations
```bash
curl \
  -H "ApiKey: xxxxx" \
  localhost:8000/info/{id}
```
