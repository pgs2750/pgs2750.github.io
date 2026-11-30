# 비밀번호 재설정 페이지 배포

`index.html`을 `pgs2750.github.io` 저장소의 `password-reset/index.html`로 배포하면 다음 주소에서 열립니다.

`https://pgs2750.github.io/password-reset/`

운영 환경에서는 페이지가 `https://api.heroesgrandmatch.com/auth/password-reset/confirm`을 호출합니다. GitHub Pages는 HTTPS이므로 현재의 HTTP API 주소를 직접 호출할 수 없습니다. `api.heroesgrandmatch.com`을 Lightsail 고정 IP에 연결하고 HTTPS 인증서를 적용해야 합니다.

백엔드 서비스 환경 파일에는 아래 값이 필요합니다.

```dotenv
SES_SMTP_HOST=email-smtp.ap-northeast-2.amazonaws.com
SES_SMTP_PORT=587
SES_SMTP_USERNAME=발급받은_SMTP_사용자명
SES_SMTP_PASSWORD=발급받은_SMTP_비밀번호
SES_FROM_EMAIL=no-reply@heroesgrandmatch.com
SES_FROM_NAME=Heroes Grand Match
PASSWORD_RESET_URL=https://pgs2750.github.io/password-reset/
```

SMTP 자격 증명은 저장소나 프론트엔드에 넣지 않습니다. `/etc/heroesgrandmatch/backend.env`처럼 서버에서만 읽을 수 있는 파일에 보관하고 권한을 `600`으로 제한합니다.

`hero-backend.service`의 `[Service]` 아래에는 다음 줄이 필요합니다.

```ini
EnvironmentFile=/etc/heroesgrandmatch/backend.env
```

변경 후 적용합니다.

```sh
sudo systemctl daemon-reload
sudo systemctl restart hero-backend.service
sudo systemctl status hero-backend.service
```
