# Indexability Audit

- Site: `https://blumeira.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 82 |
| WORTHY | 44 |
| FIX-FIRST | 0 |
| NOT-INDEXABLE | 38 |
| Hard failures | 38 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 90 | WORTHY | sitemap, title |
| `/404/` | 54 | NOT-INDEXABLE | robots_meta, canonical, sitemap, click_depth, word_count, meta_description, soft_404 |
| `/berita/` | 87 | WORTHY | sitemap, title, meta_description |
| `/bloom-box-birthday-sidoarjo` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/bloom-box-birthday-surabaya` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/bloom-box-graduation-sidoarjo` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/bloom-box-graduation-surabaya` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/bloom-box-grand-opening-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bloom-box-grand-opening-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-engagement-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-engagement-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-graduation-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-graduation-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-grand-opening-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-grand-opening-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-ulang-tahun-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-ulang-tahun-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/bouquet-wedding-sidoarjo` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/bouquet-wedding-surabaya` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/cara-order/` | 90 | WORTHY | sitemap, title |
| `/category/bloom-box-balloon/` | 91 | WORTHY | sitemap, meta_description |
| `/category/bouquet/` | 87 | WORTHY | sitemap, title, meta_description |
| `/category/flower-box/` | 87 | WORTHY | sitemap, title, meta_description |
| `/category/flower-vase/` | 91 | WORTHY | sitemap, meta_description |
| `/category/sidoarjo/` | 87 | WORTHY | sitemap, title, meta_description |
| `/category/surabaya/` | 87 | WORTHY | sitemap, title, meta_description |
| `/faq/` | 90 | WORTHY | sitemap, title |
| `/feed/` | 62 | NOT-INDEXABLE | canonical, sitemap, click_depth, word_count, title, meta_description, structured_data |
| `/flower-box-birthday-sidoarjo` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-box-birthday-surabaya` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-box-congratulation-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-congratulation-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-graduation-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-graduation-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-grand-opening-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-grand-opening-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-welcome-sign-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-welcome-sign-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-box-wisuda-sidoarjo` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-box-wisuda-surabaya` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-vase-birthday-sidoarjo` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-vase-birthday-surabaya` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-vase-graduation-sidoarjo` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-vase-graduation-surabaya` | 66 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, images_alt |
| `/flower-vase-grand-opening-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-vase-grand-opening-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-vase-welcome-sign-sidoarjo` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/flower-vase-welcome-sign-surabaya` | 62 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, images_alt |
| `/jual/bloom-box-balloon/` | 91 | WORTHY | sitemap, images_alt |
| `/jual/bouquet/` | 85 | WORTHY | sitemap, title, meta_description, images_alt |
| `/jual/flower-box/` | 89 | WORTHY | sitemap, meta_description, images_alt |
| `/jual/flower-vase/` | 91 | WORTHY | sitemap, images_alt |
| `/kebijakan-privasi/` | 94 | WORTHY | sitemap |
| `/keperluan/birthday/` | 87 | WORTHY | sitemap, title, images_alt |
| `/keperluan/congratulation/` | 87 | WORTHY | sitemap, title, images_alt |
| `/keperluan/graduation/` | 87 | WORTHY | sitemap, title, images_alt |
| `/keperluan/grand-opening/` | 85 | WORTHY | sitemap, title, meta_description, images_alt |
| `/keperluan/welcome-sign/` | 85 | WORTHY | sitemap, title, meta_description, images_alt |
| `/kontak-kami/` | 89 | WORTHY | sitemap, word_count |
| `/pengiriman-seluruh-indonesia/` | 94 | WORTHY | sitemap |
| `/pengiriman/` | 90 | WORTHY | sitemap, title |
| `/produk/blooming-hope-bouquet/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-cermin-custom/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-congratulation-curved/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-congratulation-frame/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-congratulation-rectangle/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-happy-graduation-rectangle/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-happy-graduation-simple/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-welcome-sign-wedding-frame/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-welcome-sign-wedding-rectangle/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-welcome-sign-wedding-simple/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-box-welcome-sign-wedding-wave/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-vase-blushing-beauty/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-vase-enchanted-garden-box-of-love/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/flower-vase-sunset-romance-box-of-blooms/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/pink-elegance-romance-bouquet/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/purity-and-sunshine-bouquet/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/welcome-baby-boy-hatbox-bloom-box-balloon/` | 91 | WORTHY | sitemap, meta_description |
| `/produk/welcome-baby-girl-bloom-box-balloon/` | 91 | WORTHY | sitemap, meta_description |
| `/refund-policy/` | 94 | WORTHY | sitemap |
| `/syarat-ketentuan/` | 94 | WORTHY | sitemap |
| `/tentang-kami/` | 94 | WORTHY | sitemap |
