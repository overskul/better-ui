v1.12.7

What's Changed

Fixes

* Style:
  * Fixed plugin icons getting cropped or clipped in the plugins list (Installed, Explore and Owned tabs).
  * Plugin icons now keep their original aspect ratio (`object-fit: contain`) and render fully inside their containers.
  * Plugin icon containers now use square corners (`border-radius: 0`) so square icons (e.g. AcodeX - Terminal) display all four original corners.
  * Fixed plugin icon container overflow, width/height, min-width/min-height and flex-shrink constraints.
  * Fixed the plugin detail page icon border inflating the native 80px container.

Improvements

* Style:
  * Improved plugin icon consistency across the plugins list sections.
  * Plugin list icons now stay centered vertically and horizontally.

Full Changelog: https://github.com/NanduBit/better-ui/compare/v1.12.6...v1.12.7
v1.12.6

What's Changed

Fixes

* Style:
  * Fixed Acode app settings layout issues.
  * Fixed settings cards with insufficient height.
  * Fixed description text overflow and wrapping.
  * Fixed overlapping settings items and section headings.
  * Improved spacing and padding between settings options.
  * Improved settings layout responsiveness on smaller screens.
  * Fixed vertical alignment of settings icons, titles, descriptions, and navigation arrows.

Improvements

* Style:
  * Improved native Acode settings UI compatibility.
  * Improved layout consistency across settings sections.
  * Improved handling of multiline settings descriptions.
  * Refined settings card sizing and spacing.

Full Changelog: https://github.com/NanduBit/better-ui/compare/v1.12.5...v1.12.6
