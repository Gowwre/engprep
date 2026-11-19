# EngPrep

Bộ tờ ôn thi tiếng Anh lớp 9, xây bằng [Astro](https://astro.build/).

**Live:** https://gowwre.github.io/engprep/

Ngoài 12 tờ ôn thi, site có một trang mở đầu tại `/start/`: **Đổi cách nghĩ**, đọc khoảng 10 phút trước khi chọn tờ. Trang này không nằm trong registry 12 tờ và không có câu hỏi luyện tập.

## Chạy local

```bash
npm install
npm run dev
```

Mặc định Astro chạy ở `http://localhost:4321`.

Tìm kiếm toàn site dùng chỉ mục Pagefind tạo lúc build. Chạy `npm run build` một lần trước khi `npm run dev` (và chạy lại sau khi đổi nội dung) để dev server phục vụ chỉ mục mới nhất.

## Build và preview

```bash
npm run check
npm run build
npm run preview
```

## Kiểm tra nhanh

```bash
npm run check
npm run build
npm run qa:links
npm run qa:search
```

`qa:links` kiểm tra anchor nội bộ bị thiếu và id trùng trong toàn bộ trang đã build. `qa:search` kiểm tra chỉ mục Pagefind và các marker tìm kiếm trên 12 tờ.

## Cẩm nang mở đầu

`/start/` là trang bắc cầu, không phải tờ thứ 13. Nó giữ một luận điểm (hai ngôn ngữ cất thông tin ở hai chỗ) và năm chuyển ý; mỗi chuyển ý có một sơ đồ, một bài thử 60 giây và link về tờ liên quan.

- Nội dung: `src/pages/start.astro`.
- Khung từng chuyển ý: `src/components/StartTurn.astro`.
- Style và sơ đồ: `src/styles/start.css`.
- Accent: `start` (cocoa), khai báo trong `src/styles/tokens.css`.

Trang được dẫn từ band `#start` ở trang chủ và mục “Đổi cách nghĩ” ở footer. Không thêm vào `src/data/sheets.ts` để số tờ vẫn là 12.

## Bản in / PDF

Mỗi tờ có một bản in một trang tại `/print/<slug>/`. Bản in dùng dữ liệu `Ôn nhanh`, không in toàn bộ trang web.

```bash
npm run pdf
```

Lệnh này build site, render 12 bản in bằng Chrome headless và ghi PDF vào `public/pdf/`. Cần Chrome/Chromium; đặt `CHROME_BIN` nếu Chrome không nằm trong `PATH`.

## Phát âm bằng TTSMaker

Trang Phát âm, Từ vựng, Giới từ và một số bảng từ vựng dùng audio của [TTSMaker](https://ttsmaker.com/). Danh sách core gồm 278 từ/cụm từ, nằm trong `src/data/tts-words.json` (sinh từ nội dung thật của 12 tờ). Vì site là static và API key không được lộ ra trình duyệt, audio được tạo trước ở máy local rồi commit vào `public/audio/tts/`; trình duyệt chỉ tải file MP3 cùng site.

1. Đăng ký TTSMaker Pro/Studio và tạo API key tại [API Platform](https://pro.ttsmaker.com/api-platform/api-key-list). API v2 không hỗ trợ gói Lite.
2. Copy `.env.example` thành `.env` rồi điền `TTSMAKER_API_KEY`.
3. Chạy `npm run audio` để tạo các MP3 còn thiếu và cập nhật `src/data/tts-audio.json`.
4. Chạy `npm run build` (hoặc deploy bình thường). Nên commit cả `public/audio/tts/*.mp3` và manifest để GitHub Pages phục vụ audio mà không cần key.

Script đọc `src/data/tts-words.json`, gọi API tuần tự (giới hạn 1 request/giây), tải file và bỏ qua MP3 đã có. Các lệnh phụ:

```bash
npm run audio -- --dry-run       # liệt kê từ và file, không gọi API
npm run audio -- --force         # tạo lại toàn bộ MP3
npm run audio -- --list-voices   # xem voice tiếng Anh và ID
npm run audio -- --status        # xem quota còn lại
```

Cấu hình trong `.env`: `TTSMAKER_VOICE_ID` (mặc định `1480`), `TTSMAKER_AUDIO_SPEED` (mặc định `0.9`), `TTSMAKER_HIGH_QUALITY` (`1`). Nếu một từ chưa có MP3, trình duyệt tự dùng `speechSynthesis`; nếu trình duyệt không hỗ trợ, từ vẫn hiển thị như bình thường. Build và deploy không cần API key.

Script `src/scripts/tts-audio.js` chạy trên mọi trang, tự nhận các từ core trong word chips, bảng collocation, topic vocabulary, phrasal verbs, giới từ và phần VI, rồi biến chúng thành nút nghe. Chỉ cần thêm selector vào `targets` trong script nếu muốn phủ thêm một khu vực mới.

Workflow deploy có bước tùy chọn: nếu đặt `TTSMAKER_API_KEY` làm GitHub Actions secret, CI sẽ tạo các MP3 còn thiếu trước khi build; nếu không có secret, CI dùng audio đã commit và bỏ qua bước này.

## Tiến độ học

Quiz và đề thi thử lưu tiến độ cục bộ trong `localStorage`:

- `engprep-progress-v1`: điểm tốt nhất, số lần làm, câu sai.
- `engprep-<slug>-best-state`: bài đang làm dở của từng quiz.
- `engprep-mock-state-v1`: bài thi thử đang làm dở.

Không có tài khoản và không gửi dữ liệu lên server.

## Tìm kiếm toàn site

Tìm kiếm dùng [Pagefind](https://pagefind.app/): chỉ mục được tạo một lần sau khi build, trình duyệt chỉ tải phần chỉ mục cần cho từ khoá. Không có server, không gửi truy vấn đi đâu.

- Nút tìm kiếm ở header trên mọi trang, mở bằng `Ctrl/Cmd+K`.
- Kết quả được nhóm theo tờ và trỏ đến đúng section, ví dụ `#present-perfect` hoặc `#traps`.
- Phím `/` vẫn dành cho ô lọc của từng trang; tìm kiếm toàn site dùng `Ctrl/Cmd+K`.
- Chỉ 12 tờ ôn thi được đánh chỉ mục. Trang chủ, bản in, design system, OG và session deck bị loại.
- Nội dung trùng lặp trên mobile, toolbar lọc, khung quiz và nội dung trang trí bị loại bằng `data-pagefind-ignore` / `excludeSelectors` trong `scripts/search-integration.mjs`.

Chỉ mục nằm ở `dist/pagefind/` và được tạo tự động trong `npm run build`. Khi chạy `npm run dev`, dev server phục vụ chỉ mục đã build gần nhất; chạy `npm run build` một lần sau khi đổi nội dung để cập nhật kết quả tìm kiếm.

Khi thêm section mới cho một tờ, thêm `data-pagefind-title="<nhãn section>"` vào `<section id="...">` để Pagefind tách kết quả theo section. `data-pagefind-body` và metadata của tờ đã được đặt tự động trong `BaseLayout`.

## Open Graph

Mỗi trang có metadata Open Graph/Twitter đầy đủ, canonical URL và JSON-LD. Ảnh chia sẻ 1200×630 cho trang chủ và từng tờ nằm trong `public/og/`.

Ảnh được render từ route nội bộ `/og/<slug>/` (có `noindex`) để giữ đúng font, màu accent và nội dung của từng tờ:

```bash
npm run og
```

Lệnh này build site, render lại toàn bộ 13 ảnh rồi ghi vào `public/og/`. Cần Chrome/Chromium; nếu có ImageMagick (`magick`), ảnh được render ở 2× rồi hạ về 1200×630.

## Deploy

Repo đã được cấu hình cho GitHub Pages tại `https://gowwre.github.io/engprep/`:

- `astro.config.mjs` đặt `site` và `base: '/engprep/'`
- Mỗi lần push lên `main`, workflow `.github/workflows/deploy.yml` sẽ chạy `npm ci`, `npm run check`, `npm run build` và deploy `dist/` lên Pages
- Có thể chạy lại thủ công bằng `gh workflow run deploy.yml`

Khi đổi tên repo, dùng custom domain hoặc deploy ở một đường dẫn khác, cập nhật `site`/`base` trong `astro.config.mjs`. Các link nội bộ đã đi qua `src/lib/urls.ts` nên sẽ tự cập nhật theo `base`.

## Design system

Hướng thiết kế đã chốt được codify thành token và primitive dùng chung:

- `src/styles/tokens.css` — palette, semantic alias, accent role, type/space/radius/shadow/motion, dark và print.
- `src/styles/base.css` — reset, document, focus, container, skip link, reduced motion.
- `src/styles/ui.css` — nút, badge, chip, card, callout, map card, table, empty state.
- `src/lib/accents.ts` — mapping accent của 12 tờ, dùng chung cho header, trang chủ và OG.
- `DESIGN-SYSTEM.md` — quy ước đầy đủ.
- `/design-system/` — trang tham chiếu sống, `noindex`, xem token và component ở cả light/dark.

Khi thêm component hoặc tờ mới, dùng `data-accent` thay vì hard-code màu, và ưu tiên primitive trong `ui.css` trước khi viết CSS riêng.

## Cấu trúc

```text
src/
├── assets/fonts/          # font self-hosted (Be Vietnam Pro, Lora, Roboto Mono)
├── components/
│   ├── BrandMark.astro
│   ├── ClueCard.astro     # manh mối điền khuyết
│   ├── CommunicationCard.astro # chức năng giao tiếp
│   ├── EmptyState.astro   # trạng thái “không tìm thấy” của bộ lọc
│   ├── FigurePanel.astro  # khung sơ đồ / hình minh hoạ dùng chung
│   ├── FilterToolbar.astro # tabs + ô tìm kiếm + đếm kết quả
│   ├── MovementScene.astro # hình minh hoạ giới từ chuyển động
│   ├── PageNav.astro
│   ├── QuizPanel.astro    # khung quiz dùng chung cho mọi tờ
│   ├── QuickReview.astro  # lớp Ôn nhanh 3 tab
│   ├── PrintSheet.astro   # bản in một trang
│   ├── SearchDialog.astro # command palette tìm kiếm toàn site
│   ├── SectionHead.astro  # kicker + tiêu đề + lead + aside
│   ├── SignalCard.astro   # dấu hiệu nhận biết → thì
│   ├── SiteFooter.astro
│   ├── SiteHeader.astro
│   ├── StepCard.astro     # thẻ bước làm bài có số thứ tự
│   ├── StartTurn.astro    # khung một chuyển ý của cẩm nang /start/
│   ├── StudyStackVisual.astro # thẻ hero, sticky note và stamp
│   ├── TableShell.astro   # wrapper + caption + hint cho bảng
│   ├── TenseCard.astro    # thẻ công thức một thì
│   ├── TrapCard.astro     # câu sai / câu đúng / lý do
│   └── WordFamilyCard.astro # thẻ họ từ
├── data/
│   ├── quick-review.ts    # nội dung Ôn nhanh cho 12 tờ
│   ├── sheets.ts          # registry của tất cả tờ ôn thi
│   ├── tts-words.json     # 278 từ/cụm từ core cần tạo audio
│   └── tts-audio.json     # manifest audio TTSMaker (tạo bởi npm run audio)
├── layouts/
│   ├── BaseLayout.astro   # head, theme, header/footer, shared JS
│   ├── PrintLayout.astro  # layout tối giản cho bản in
│   └── SheetLayout.astro  # hero + page nav cho một tờ
├── lib/
│   ├── accents.ts         # mapping accent cho 12 tờ (header, home, OG)
│   ├── tts.js             # chuẩn hoá từ và tên file audio dùng chung
│   └── urls.ts            # helper link có hỗ trợ base
├── pages/
│   ├── print/
│   │   └── [slug].astro   # bản in một trang
│   ├── og/
│   │   └── [slug].astro   # render ảnh Open Graph 1200×630
│   ├── design-system.astro # style guide sống (noindex)
│   ├── start.astro        # cẩm nang mở đầu /start/
│   └── <slug>.astro       # một page cho mỗi tờ
├── scripts/
│   ├── lib/
│   │   ├── filter.js      # filter + search dùng chung
│   │   ├── progress.js    # điểm và tiến độ local
│   │   └── quiz.js        # engine trắc nghiệm dùng chung
│   ├── generate-og.mjs    # render PNG vào public/og/
│   ├── generate-pdf.mjs   # render PDF vào public/pdf/
│   ├── generate-audio.mjs # tạo MP3 TTSMaker vào public/audio/tts/
│   ├── home.js            # tab trang chủ, tìm tờ, tiến độ
│   ├── search.js          # tải Pagefind, lọc/nhóm kết quả, bàn phím
│   ├── site.js            # theme, menu, print, scrollspy
│   ├── tts-audio.js       # phát audio và fallback speechSynthesis
│   └── <slug>.js          # câu hỏi + cấu hình riêng của từng tờ
└── styles/
    ├── fonts.css          # @font-face
    ├── tokens.css         # design tokens + accent + dark/print
    ├── base.css           # reset, document, a11y, container
    ├── ui.css             # primitive dùng chung
    ├── figures.css        # khung figure, caption và legend dùng chung
    ├── quick-review.css   # lớp Ôn nhanh
    ├── print.css          # bản in A4 và preview
    ├── global.css         # entry point: fonts + tokens + base + ui + styles + quick-review + figures + search
    ├── search.css         # command palette, nhóm kết quả, mobile, dark mode
    ├── styles.css         # layout, header/footer, hero, quiz shell, 12 thì
    ├── og.css             # style cho ảnh Open Graph
    ├── design-system.css  # layout riêng của trang style guide
    ├── start.css          # style + sơ đồ của cẩm nang /start/
    └── <slug>.css         # style riêng, chỉ load ở page tương ứng
```

Các script ở thư mục `scripts/` gốc repo: `search-integration.mjs` (tạo chỉ mục Pagefind khi build và phục vụ trong dev), `generate-og.mjs`, `generate-pdf.mjs`, `qa-links.mjs`, `qa-search.mjs`.

Mỗi page import `global.css` trước rồi mới import CSS riêng của trang:

```astro
---
import '../styles/global.css';
import SheetLayout from '../layouts/SheetLayout.astro';
import QuizPanel from '../components/QuizPanel.astro';
import '../styles/<slug>.css';
---
```

Thứ tự này giữ cascade đúng và để mỗi route chỉ tải stylesheet nó cần. Trang chủ import thêm `home.css`; trang 12 thì dùng luôn phần tenses trong `styles.css`.

Class nào được dùng ở nhiều trang phải nằm trong `styles.css` hoặc `ui.css`, không đặt trong CSS riêng của một trang — nếu không các trang khác sẽ mất style sau khi tách CSS theo route. Primitive mới (nút, badge, card, callout, bảng, map card) đặt trong `ui.css`; token mới đặt trong `tokens.css`.

## Thêm một tờ ôn thi mới

1. Thêm slug mới vào union `SheetSlug`, rồi thêm một object vào `sheets` trong `src/data/sheets.ts`:
   - `slug`, `href` (dùng `sitePath('slug/')`)
   - tiêu đề, mô tả, badge, preview, highlights
   - `questionCount` phải khớp số câu trong script của trang
   - `sections` cho thanh điều hướng trong trang
   - mỗi `<section id="...">` cần thêm `data-pagefind-title="<nhãn>"` để tìm kiếm trả về đúng section
   - `hero` cho phần mở đầu
   - `accent`: hiện có `tenses`, `prep`, `word`, `reading`, `sound`, `write`, `vocab`, `cloze`, `signs`, `grammar`, `sentence` và `mock`; thêm biến thể CSS nếu muốn màu mới
2. Tạo `src/pages/<slug>.astro`, import `global.css`, layout, các component dùng chung và CSS riêng như mẫu ở trên.
   - `SectionHead` cho tiêu đề từng section.
   - `StudyStackVisual` cho thẻ hero (truyền nội dung mặt trước qua slot).
   - `FilterToolbar` + `EmptyState` nếu section có bộ lọc.
   - `TableShell` cho bảng có caption và gợi ý kéo ngang.
   - `StepCard` cho các bước làm bài có số thứ tự.
   - `FigurePanel` cho sơ đồ, biểu đồ hoặc hình minh hoạ có caption.
   - `TrapCard` cho các cặp câu sai/câu đúng.
   - Các thẻ chuyên biệt: `TenseCard`, `WordFamilyCard`, `SignalCard`, `ClueCard`, `CommunicationCard`.
   - Lưới thẻ dùng `map-grid` + `map-card`; bảng dùng `TableShell` với `wrapperClass="table-shell"` và `tableClass="data-table <slug>-table"`.
   - Đặt `data-accent="<accent>"` ở khối cha để primitive tự lấy màu accent của tờ.
3. Dùng khung quiz chung trong section luyện tập:

```astro
<QuizPanel total={16} />
```

4. Tạo `src/scripts/<slug>.js` với mảng `questions` và gọi engine dùng chung. Không copy lại phần render/chấm điểm:

```js
import { initQuiz } from './lib/quiz.js';

const questions = [/* ... */];

initQuiz({
  questions,
  storageKey: 'engprep-<slug>-best',
  reviewLinks: [{ href: '#<section>', label: 'Ôn lại lý thuyết' }]
});
```

5. Nếu trang có bộ lọc/tìm kiếm, dùng `initFilter` từ `src/scripts/lib/filter.js` thay vì viết lại logic `hidden`, đếm kết quả và nút xoá.
6. Import script bằng thẻ `<script>` ở cuối page:

```astro
<script>
  import '../scripts/<slug>.js';
</script>
```

Header, footer, navigation và danh sách trên trang chủ tự động lấy từ registry, không cần sửa thủ công.
