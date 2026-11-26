# http-debug

HTTP container that echoes request information for debugging.

Any request returns a JSON document with the request headers, client and remote IP, hostname and timestamp. A second endpoint exposes the container environment, making the image useful for checking what a proxy or platform actually forwards.

## Usage

```bash
docker build -t http-debug .
docker run --rm -p 8080:8080 http-debug
```

## Endpoints

- any path — request details
- `/env` — environment variables
- `/favicon.ico` — empty response

## License

MIT
