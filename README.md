# Lab 14: Lighthouse Performance Optimization

Live page: https://khatalsohail.github.io/Lighthouse-test-1/

Tested with PageSpeed Insights (Lighthouse), mobile mode.

| Score | Before | After |
|---|---|---|
| Performance | 82 | 98 |
| Accessibility | 84 | 100 |
| Best Practices | 100 | 100 |
| SEO | 91 | 100 |

Largest Contentful Paint improved from 4.7 s to 2.4 s, and Cumulative Layout Shift from 0.072 to 0.

## Changes Made
- Replaced the 4000px image with an 800px WebP image to load faster
- Added image width, height and high fetch priority
- Added alt text and the page language for screen readers
- Darkened paragraph text to fix low contrast
- Added a main landmark and used h2 for section headings
- Added a meta description for SEO

## Before
![Before scores](screenshots/before-scores.png)
![Before metrics](screenshots/before-metrics.png)
![Before accessibility](screenshots/before-accessibility.png)

## After
![After scores](screenshots/after-scores.png)
![After metrics](screenshots/after-metrics.png)
![After accessibility](screenshots/after-accessibility.png)

## Mobile View
![Mobile view](screenshots/mobile-view.png)