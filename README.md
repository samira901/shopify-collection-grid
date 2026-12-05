# Shopify Collection Grid

A standalone Online Store 2.0 section inspired by the collection navigation in **Nestward Home**, an independent Shopify portfolio project. The grid helps shoppers jump directly to a collection. It does not add filters to collection pages or change products, prices, or inventory.

## What it does

- Lets merchants select up to six collections and edit the heading in the theme editor.
- Shows one, two, or three columns as the viewport widens.
- Uses responsive collection images from Shopify, with a built-in fallback for collections without an image.
- Provides visible keyboard focus and readable link labels without JavaScript.

## Layout previews

[Desktop preview](desktop.png) · [Mobile preview](mobile.png)

## Try it in a duplicate theme

1. Duplicate your theme and keep it unpublished while testing.
2. In **Online Store → Themes → Edit code**, copy `portfolio-collection-grid.liquid` into the duplicate theme’s `sections` directory.
3. In the theme editor, open the homepage, choose **Add section → Portfolio collection grid**, then select a few collections. Preview before publishing any theme changes.

## Preview checklist

Try three collections and one without a featured image. Check the one-, two-, and three-column layouts, tab through the cards, verify the collection links, and remove all selections to confirm the section is hidden on the storefront. An empty section shows a setup note only in the theme editor.

This package contains no client or employer code, store credentials, or product assets. The section passed a Shopify Liquid parser check. Its layout and keyboard focus were tested at 390, 768, and 1280 pixels using a browser fixture with sample data. Previews are not screenshots from a live Shopify theme.
