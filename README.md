This repo contains all the files for the site.
All sorted in accordance with the order and pages in which it is.

# surrey_cricketers_website
https://surreycricketers.com/

## How it is laid out

The site runs on WordPress (Flatsome theme). Each page is built from **Custom HTML blocks**, and each file here is one of those blocks. The number at the start of the file name is its place on the page, top to bottom.

| Folder | Page | Address |
|---|---|---|
| `home/` | Home (18 blocks) | https://surreycricketers.com/ |
| `gallery/` | Gallery (5 blocks) | https://surreycricketers.com/gallery/ |
| `book/` | Book a table (5 blocks) | https://surreycricketers.com/book/ |
| `privacy-policy/` | Privacy Policy (5 blocks) | https://surreycricketers.com/privacy-policy/ |
| `work-with-us/` | Work with us (5 blocks) | https://surreycricketers.com/work-with-us/ |

The header and footer are a block on every page, not one shared part of the theme. To change a menu link or the opening hours, change it on all five pages: `02-header.html` in each folder, and `17-footer.html` (Home) or `04-footer.html` (the others).

## Editing a block

1. In WordPress go to **Pages**, open the page and click **Edit**.
2. Open the **List View** (the icon with three lines, top left) to see the blocks in order. Click the one you want.
3. Change the code in the block, or select everything in it and paste in the file from here.
4. Click **Save**.

The comment at the top of each file says what the block is and how to change it. It is fine to paste it in with the code.

Two things to know:
- **Be careful with a less-than sign (`<`) in new `<style>` or `<script>` code.** WordPress can garble it. Where you can, write the comparison the other way round (`b > a` instead of `a < b`), and check the page after saving.
- Photos use `i0.wp.com/...?w=` addresses so they are resized for the screen. When changing a photo, change every size of the address (in `src` and `srcset`).

## Redirects

Old addresses send visitors to the new pages (Tools > Redirection, all 301):

| From | To |
|---|---|
| /demos/business-demos/booking/ | /book/ |
| /elements/galleries/ | /gallery/ |
| /elements/food/ | /#tsc-menus |
| /christmas-2025/ | /#tsc-christmas |
| /christmas-2025-2/ | /#tsc-christmas |
| /christmas/ | /#tsc-christmas |
| /new-years/ | /#tsc-nye |
| /valentines/ | / |
| /tsc-hp19/ | / |
| /home-new-design/ | / |
| /book-new-design/ | /book/ |
