# Notes on HR Onboarding Document Check, built with Linux Docker Node.js

> Match a new hire's selfie to the identity document during onboarding.

**Engine:** Liveness service, port 8093  
**Deployment:** On-premise Linux or Docker  
**Language:** JavaScript  
**SDK repo:** [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux)

## Run it

1. Run `npm install`.
2. Start the liveness service on port 8093 and activate it.
3. Run `node server.js`, or `FACE_SDK_URL=http://127.0.0.1:8093 node server.js`.

## Troubleshooting

- **Error -19, image not suitable.** Send a clear, decodable JPEG with one face.
- **No authentication on the service.** Keep it on 127.0.0.1 or behind a gateway before exposing it.

## How it works

```
Browser  ->  Backend (JavaScript, :8000)  ->  FaceOnLive service (:8093)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `server.js`
- `package.json`
- `Dockerfile`

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8093` | Address of the on-premise service |
| `PORT` | `8000` | Port for this backend |

## About the use case

HR teams verify right-to-work checks in one step. Keep the process consistent for every new hire.

## Feedback

Found something off? Open an issue here. Engine questions belong in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
