# sk-test-site-nowp

Throwaway static test site, used only to test SeoKraft PR #310 (whole-site reading + daily change
check) live, for the no-WordPress / sitemap-based leg of the test. Fictional placeholder business,
no real names or contact details. Safe to delete once the test is done — see
`queue/testing/pr-seokraft-310.md` in the seokraft-marketing repo for status.

## Products folder
`produse/` holds 5 fake product pages for the product tests (seokraft #315, #317, #333): Product JSON-LD with name and availability, no price. `fiddle-leaf-fig` is out of stock; `golden-pothos` is a duplicate whose canonical points to `pothos-golden`.

`blog/` holds copies of the two blog pages (`care-tips.html`, `seasonal.html`) so a separate blog address has real pages in the sitemap (whole-site live test, seokraft #336; products-file tests #330/#332).
