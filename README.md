# blog-images

공개 블로그 이미지 에셋 저장소입니다. (Public blog image assets)

- **용도**: 블로그 게시글(Google Blogger / GitHub Pages / 티스토리 등)에 넣을 직접 만든 이미지(썸네일·삽화·스크린샷) 보관 및 `raw.githubusercontent.com` URL 제공
- **경로 규칙(권장)**: `posts/YYYY-MM/<글슬러그>/<파일명>` (예: `posts/2026-12/moneynote-7/thumb.png`)
- **URL 형식**: `https://raw.githubusercontent.com/ohmyloveq-source/blog-images/main/<저장소 내 경로>`
- **업로드 도구**: 로컬 작업 환경의 `work/google_api/gh_upload_image.py`
  ```bash
  python3 gh_upload_image.py <로컬 이미지 경로> posts/2026-12/<슬러그>/<파일명>
  ```

## 주의

- 이 저장소는 **누구나 볼 수 있는 공개 저장소**입니다.
- 개인정보(실명·연락처·주소·계좌번호·신분증·사진 등), 비밀번호, API 키, 토큰, 인증서처럼 민감한 정보가 담긴 파일이나 이미지는 **절대 올리지 않습니다.**
- 기존 `Cho` 저장소와는 별개이며, 이 저장소는 블로그 이미지 전용입니다.
