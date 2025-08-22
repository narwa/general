### run in podman

```bash
podman run -d --name waha   --pod waha-pod   --restart=unless-stopped   -v waha_data:/app/data   -e ENGINE=GOWS   -e TZ=Asia/Jakarta   -e LANG=en   -e WHATSAPP_SWAGGER_ENABLED=false   -e WAHA_DASHBOARD_ENABLED=false   -e WAHA_DASHBOARD_USERNAME=narwanto   -e WAHA_DASHBOARD_PASSWORD=Welcome1   -e WHATSAPP_SWAGGER_USERNAME=narwanto   -e WHATSAPP_SWAGGER_PASSWORD=Welcome1   -e WEBHOOK_URL=https://waha.obahnow.com/   -e WAHA_API_KEY='sha512:523f4738baa1d8ee0563e2703da10e0db5b62588e1eaaea1850fbea0c6b12b3b25874dc2613fd57ce69235ae5331d66cc3f580605fdde7195e23a1eb9518060e'   docker.io/devlikeapro/waha@sha256:8e2e593143a01e756bd8e63b602f32b1006a87918f26f6573a3025e86d106c6f
```