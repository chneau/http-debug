# http-debug

HTTP container that echoes request information for debugging.

## Usage

```bash
docker build -t http-debug .
docker run --rm -p 8080:8080 http-debug
```

## Endpoints

- any path — request headers, client IP, remote IP, hostname and timestamp
- `/env` — environment variables of the container
- `/favicon.ico` — empty response

## License

MIT
