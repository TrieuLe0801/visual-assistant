# UI Plan — Studio ảnh AI

Last updated: 2026-11-27
Status: Studio redesign implemented in frontend

## Navigation and screens

- Auth screen: đăng nhập bằng email/mật khẩu. Form đăng ký chỉ hiện khi server
  bật `REGISTRATION_ENABLED`.
- Thư viện: ảnh theo thứ tự mới nhất, trạng thái và prompt tóm tắt.
- Tạo ảnh: một prompt văn bản, hỗ trợ mô tả bằng tiếng Việt, và nút tạo. Không
  chỉ có lựa chọn số lượng 1–6 ảnh; không có lựa chọn provider, model, tỉ lệ,
  kích thước hoặc tham số ảnh khác.
- Chi tiết ảnh: ảnh, prompt đầy đủ, trạng thái, thời điểm, liên kết tải, ảnh
  nguồn/ảnh liên quan, form chỉnh sửa và form tạo biến thể.

## Behavior

- Hiển thị đang tải/đang xử lý và khóa nút khi có request đang chạy.
- Giữ prompt gốc trong lịch sử; model ngôn ngữ diễn đạt yêu cầu cho model ảnh.
- Thành công chỉ hiện sau response đã lưu của server.
- Lỗi auth, provider, model capability, response hoặc storage được trình bày rõ;
  không render ảnh nguồn như kết quả vừa tạo.
- Khi người dùng chuyển giữa ảnh dẫn xuất, hiển thị prompt và quan hệ đúng.
- Logout xóa dữ liệu trên giao diện hiện tại. Login mới tải lại thư viện từ API.
- Responsive cho desktop và mobile; nhãn, trạng thái và form có accessible
  name, focus state, keyboard control.

## Verification targets

Kiểm tra đăng ký/đăng nhập, create, edit, variation, detail/download, owner
isolation, lỗi provider/storage, refresh/login lại và backend restart.

## UX refinement — 2026-11-09

- Giữ giao diện xanh trung tính hiện có; tăng cỡ chữ nội dung, độ tương phản,
  kích thước vùng bấm và focus ring. Tôn trọng `prefers-reduced-motion`.
- Mobile dùng điều hướng dưới màn hình có nhãn cho thư viện, tạo ảnh và đăng
  xuất. Chừa khoảng trống để nội dung không bị thanh điều hướng che.
- Lỗi tải thư viện có nút thử lại. Lỗi tạo ảnh giữ prompt đã nhập và hiện thông
  báo tiếng Việt cho các lỗi API thường gặp. Trạng thái đang xử lý phân biệt
  chỉnh sửa với biến thể.
- Các phản hồi thư viện hoặc tạo ảnh thuộc phiên đã đăng xuất không được đưa
  vào giao diện của phiên tiếp theo.

## Temporary registration pause — 2026-11-10

- Hide the registration tab while the server reports registration disabled.
- Keep the login form available for existing accounts.

## Visual refresh — 2026-11-23

- Keep image content as the visual focus: three-column desktop gallery, two-column tablet gallery, and two-column phone gallery with larger thumbnails and clearer metadata.
- Use warmer neutral surfaces, translucent navigation chrome, restrained green gradient actions, and editorial headline sizing. This follows current bold typography and human, organic visual direction without adding decorative content to the workflow.
- Keep primary controls at least 44px high, visible keyboard focus, readable prompt text, and reduced-motion handling. Layout remains usable at 320px without horizontal overflow.
- Research references: [Figma web design trends](https://www.figma.com/resource-library/web-design-trends/), [Adobe Creative Trends 2026](https://business.adobe.com/uk/resources/creative-trends-report.html), and [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- Browser automation could not attach to the local app host in this session; HTTP availability and production build remain separate evidence.

## Studio redesign — 2026-11-24

Coding goal: make the existing studio feel like a calm editorial workspace.
The library now gives image scanning more space, the create view gives the
prompt one clear stage, and detail keeps source, status and next actions close
to the selected image. The redesign uses warm neutral surfaces, deep green
actions, pill controls and restrained depth. It keeps existing React/CSS
architecture and all API behavior.

Research applied: Figma's 2026 web report emphasizes immediacy and fluid
product flow; Adobe's 2026 forecast emphasizes human, sensory and authentic
visual work; WCAG 2.2 remains the accessibility baseline. Sources:
[Figma](https://www.figma.com/resource-library/web-development-trends/),
[Adobe](https://business.adobe.com/uk/resources/creative-trends-report.html),
[WCAG 2.2](https://www.w3.org/TR/WCAG22/).

Acceptance mapping:

- Auth, registration gating and errors: achieved; JSX behavior unchanged,
  panel hierarchy and focus treatment refreshed.
- Library image-first scan, CTA, loading/empty/error states: achieved; cards,
  spacing and toolbar hierarchy refreshed.
- Create prompt and 1–6 selector with per-image progress: achieved; prompt
  stage enlarged and selector remains the only user generation choice.
- Detail metadata, download, delete, edit, variation and related history:
  achieved; image and action hierarchy refreshed.
- Keyboard focus, touch targets, reduced motion and 320px reflow: achieved in
  CSS; browser verification remains required.
- Stored-output success and server-controlled provider settings: achieved by
  preserving existing handlers and API contracts; no backend changes.

### Library rediscovery — 2026-11-24 correction

The library now has a client-side prompt search and status filter for all,
completed, processing and failed records. Filtering happens on loaded records,
so retry/loading behavior and owner-scoped API calls remain unchanged. A
distinct no-match state avoids confusing an empty account with a filtered
result. Controls retain accessible labels and stack at 320px.

## Version groups — 2026-11-27

- Library presents one card per image lineage. Card shows newest version and
  version count; prompt search and status filtering inspect every version.
- Detail includes keyboard-friendly chronological V1/V2 selector with current
  selection, status and timestamp. Each version keeps prompt, download,
  edit/variation source and delete action.
- Deleting selected version moves selection to another version in same lineage;
  deleting final version returns to library. Storage remains one file per result.

## Progress and action clarity — 2026-11-27

- Create 1–6 now runs up to two requests concurrently and reports completed
  attempts, successful stored images and active requests. Active requests use
  an indeterminate sweep;
  the UI does not invent provider phases or percentage progress.
- Edit and variation show an explicit saving state, lock duplicate submits and
  keep the selected version as source. Create/edit/variation/download controls
  use stronger visual hierarchy and task-specific labels; delete remains a
  separate destructive action.
- After generation requests settle, the UI labels the library refresh phase
  while it reloads stored results.

## Proposed UX backlog — 2026-12-11 (not implemented)

This is a proposal for the existing studio, not a new visual system. Research
checked the current `App.tsx`, `styles.css`, `ux-polish.css`, browser scenarios,
this plan and the product ADRs. A read-only review of mocked desktop (1440px)
and phone (390px) screens covered library, create and detail. The mocked image
and account were synthetic; these observations do not establish live-provider
or deployed behavior.

[Oil UI's public README](https://github.com/oil-oil/oil-ui#what-the-open-source-edition-does)
informs the method: lead with the user's task, review real desktop and mobile
screens, walk through primary interactions, then remove visual noise. Its public
edition offers one-round visual review and a lightweight UX walkthrough.
Existing-codebase renovation, deep forms/states rules, workspace governance and
multi-round polish are listed as Pro. These proposals are our own analysis of
this app; no Oil UI assets, scripts, paid guidance or generated designs were
copied. Keep the warm neutral canvas, deep green actions, image-first gallery,
Vietnamese copy, current CSS tokens and React components.

Priority reflects risk to the create-to-library outcome, then friction in
continuing from a saved image. Each item needs a separate implementation brief
and measured browser review before it can be marked done.

### P0 — Make batch outcome and refresh failure recoverable

**Observed:** Create already shows completed attempts, stored-image count and
active requests. After a partial batch, `createImage` clears the prompt when
any image succeeds, switches to library and shows `5/6 ảnh đã tạo` in a global
alert. If the subsequent library reload fails, the alert and stale cards do not
clearly distinguish stored results from a failed refresh.

**Proposal:** Keep a compact batch receipt until dismissed: requested,
stored and failed counts, with links to newly stored versions. Preserve the
submitted prompt for a partial or wholly failed batch and offer an explicit
“Thử lại lượt thất bại” action that sends only the failed count after user
activation. When storage succeeded but library reload failed, say that images
were saved and offer “Tải lại thư viện”; do not start generation again. Keep
per-attempt requests, at most two in flight, and success only after a stored
response. Do not infer provider phases or percentage progress.

**Validate:** Mock six attempts with one provider failure, then a library GET
failure. Confirm five stored images remain discoverable, receipt says 5/6,
retry sends exactly one new POST, reload sends no POST, prompt survives until
the user changes or dismisses it, and no failed source is shown as new output.
Test keyboard focus and screen-reader announcement for receipt and actions.

### P0 — Keep a successful thumbnail visible when latest version fails

**Observed:** Library groups versions into one card and uses the newest record
as representative. A failed latest edit therefore replaces a usable image
thumbnail with a failure placeholder, although an older successful version
remains in the group. The card can still open detail, but the gallery loses its
image-first scan.

**Proposal:** Use the newest successful version for the card thumbnail when
one exists. Show a separate, explicit latest-attempt failure badge and the
version count; opening the card selects the latest attempt so its error is
visible. If no version succeeded, keep the failure placeholder. Keep search
and status filtering across all versions. Never label a failed latest attempt
as successful or show its source as a newly created result.

**Validate:** With V1 succeeded and V2 failed, card shows V1 pixels plus “Lần
mới nhất thất bại”, opens V2 error and offers V1 in the selector. Failed filter
finds the group. With only failed versions, no image file is requested. Run
desktop and 320px/390px checks with long Vietnamese prompts.

### P1 — Put the creation task first on small screens

**Observed:** At 390px, the long introduction fills much of the first screen;
the prompt starts lower and the count/submit controls sit below the viewport.
Desktop's two-column composition gives the prompt an appropriate main stage.

**Proposal:** At phone widths, put a concise heading and prompt form first;
move the longer guidance into short help below the form or an accessible
disclosure. Keep the 1–6 selector adjacent to the submit action. If a sticky
submit is tested, keep it outside the keyboard-covered area and above the
bottom navigation with safe-area spacing; prefer normal flow if either check
fails. Do not add provider, model, size, aspect or other generation controls.

**Validate:** At 320px and 390px, prompt, count and submit are reachable
without horizontal scroll or bottom-nav overlap; focusing the textarea and
opening the software keyboard leaves the action reachable. Count remains the
only generation parameter. At tablet/desktop widths, preserve the existing
prompt-first balance and a visible focus ring.

### P1 — Clarify source and selected version in detail

**Observed:** Detail has a chronological V1/V2 selector, full prompt, status,
download and separate edit/variation forms. Its origin note only says the image
came from a source. On the 390px screenshot, the second version chip is clipped
inside the horizontal list without a visible scroll cue.

**Proposal:** Show the selected version's operation, V-number and source
V-number near its prompt, linking to the source version only when that record
is present in the owner-scoped response. For a deleted source, show a neutral
“Ảnh nguồn không còn trong thư viện” label without a broken link. Give the
horizontal version list a visible edge cue or controlled previous/next buttons
and scroll the selected chip into view. Keep the selected version as the source
for both edit and variation; never silently switch to the group root.

**Validate:** For generate → edit → edit and variation chains, switching chips
changes preview, prompt, status, download and source label together. Keyboard
users can reach each version, see `aria-pressed`, and keep selected chip visible
at 320px/390px. A deleted parent reveals no file or prompt from another owner.

### P2 — Make long-running edit and variation states easier to recover from

**Observed:** Derived actions share a detail page and already lock duplicate
submits with a saving status. A provider failure appears in the page-level
alert while the selected source remains visible; the alert is distant from the
form on a long phone page.

**Proposal:** Add a form-local result message beside the action that failed,
with safe, actionable copy and a retry using the retained prompt. Keep global
errors for page-wide failures. Distinguish request processing from saving only
when the API provides that state; otherwise use one truthful “Đang xử lý và
lưu” message. Preserve both drafts when switching versions or returning from
an error, unless the user explicitly clears them.

**Validate:** Mock provider timeout, unsupported operation and storage failure
for each form. Error appears next to its form, keeps source/selected version and
draft, and retry sends one request for that version. No success image appears
before API storage succeeds. Check `role="alert"`, focus return, 44px targets,
contrast and `prefers-reduced-motion` at phone and desktop widths.

**Shared acceptance gate:** Use deterministic mocked `/api/**` Playwright
scenarios for empty/loading/error/partial states at 320px, 390px, 768px and
1280px, with long Vietnamese text and keyboard navigation. Run frontend build
and the full browser suite; run backend owner-isolation tests if an API contract
changes. Keep offline UI evidence separate from live provider, deployed health
and real account checks. Do not change this plan's status to implemented until
the selected proposals have code, tests and recorded verification.
