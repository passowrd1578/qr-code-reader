# QR Code Reader

QR 코드 이미지를 붙여넣어 URL 또는 텍스트를 확인하는 간단한 웹 도구입니다.

## 웹에서 바로 실행

[QR 코드 리더 미리보기](https://passowrd1578.github.io/qr-code-reader/)

## 사용 방법

1. 저장소를 클론하거나 ZIP으로 다운로드합니다.
2. `index.html`을 브라우저에서 엽니다.
3. `Ctrl+V`로 QR 이미지 붙여넣기, 파일 선택 또는 드래그 앤 드롭을 사용합니다.
4. 인식된 주소를 복사하거나 HTTP/HTTPS 링크를 열 수 있습니다.

## 구성

- `index.html`: UI 및 QR 인식 로직
- `jsQR.js`: jsQR v1.4.0 QR 코드 인식 라이브러리
- `jsQR-LICENSE.txt`: jsQR의 Apache-2.0 라이선스

이미지는 브라우저에서 처리되며 서버로 전송되지 않습니다. 별도 서버나 빌드 도구가 필요하지 않습니다.
