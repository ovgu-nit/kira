# KIRA Project Website

## Technical Details
This website is built with:

- [Jekyll](https://jekyllrb.com/) - Static site generator
- [Petridish theme](https://github.com/peterdesmet/petridish) - Research project website theme
- [GitHub Pages](https://pages.github.com/) for hosting

## Local Development

1. Install Ruby and Bundler
2. Clone this repository:
   ```bash
   git clone https://github.com/ovgu-nit/kira
   cd kira
   ```
3. Install dependencies:
   > In case you place your repository on a external/secondary drive under Linux you may have to point your bundle install to a different linux native drive, because when the external/secondary drive is mounted on a filesystem or mount option (such as NTFS, exFAT, FAT32, or a restrictive Linux mount) it blocks `chmod` / permission changes (Operation not permitted) during `install -c -m 0755` and the whole install will not work. Look at [Fix your Bundle Install Location](#fix-your-bundle-install-location)
   
   ```bash
   bundle install
   ```
5. Start local server:
   ```bash
   bundle exec jekyll serve
   ```
6. View website at: http://localhost:4000

### Fix your Bundle Install Location
Run this to fix the install path before `bundle install` (Make sure to point it at a location in a supported file system format that is mounted non restrictively - usually `~` will fulfil this):
```bash
bundle config set --local path '~/jekyll-bundle/kira'
```
