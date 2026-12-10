# Real

The landing page for **Real: Rental Property Investor**, the iPhone app for landlords and
buy-to-let investors.

## This repository

A static site, the same setup as `runtodrive.app`: plain HTML and CSS, no build step, no
dependencies, no framework. GitHub Pages serves `main` from the repository root.

```
index.html      Landing page
style.css       Styles (palette from the App Store deck and Real/DesignSystem)
fonts/          Montserrat, self-hosted (SIL Open Font License, see LICENSE-montserrat.txt)
img/            Phone renders, illustrations, icon, Open Graph image, Apple's App Store badge
```

## Images

Phone renders are the English iPhone App Store screenshots
placed in the deck's phone frame. All data on them is the deck's fictional portfolio.
`img/foldable.webp` is an illustration of the open foldable layout built from two of those screens:
replace it with a real iPhone Duo capture once the Duo screenshot deck exists.

## Contact address

The contact address is stored reversed in `data-u`/`data-d` and assembled on click, so it never
appears in the page source.

## Legal

The App Store badge is Apple's official artwork, used unmodified, with Apple's trademark credit in the footer.
The privacy policy is hosted separately until its pages move here.
