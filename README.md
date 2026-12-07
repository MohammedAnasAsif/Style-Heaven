# STYLE HEAVEN

*Your Style, Your Heaven.*

Website for **Style Heaven**, a satin accessories brand from Trichy, Tamil Nadu: scrunchies, eye masks, pillow covers, hair bows, sleep sets and gifting sets.

**Live site:** https://mohammedanasasif.github.io/Style-Heaven/

## How ordering works

There is no payment gateway. Customers add products to the cart, fill in their delivery details and tap **Send order on WhatsApp**. The full order (items, colours, quantities, subtotal and address) opens as a WhatsApp message to +91 80562 21231. Payment and delivery are confirmed in the chat.

## Products and prices

| Product | Sizes and prices |
|---|---|
| Satin Scrunchie | S ₹20, M ₹30, L ₹50, XL ₹70 |
| Satin Eye Mask | Small ₹79, Large ₹99 |
| Satin Pillow Cover | Full 25″×18″ ₹119, Queen 30″×20″ ₹129, King 35″×20″ ₹149 |
| Satin Bow Clip | Small ₹40, Large ₹60 |
| Satin Sleep Set (Set of 3) | Scrunchie + eye mask + pillow cover ₹229 |
| Scrunchie & Eye Mask (Set of 2) | ₹119 |
| Custom Gift Box | Price on request, planned on WhatsApp |

Every product comes in 20 shades, grouped into three colour ranges. Customers pick a range first, then a shade:

- **Neutral:** Ivory, Beige, Taupe, Chocolate Brown, Black, Grey
- **Pastel:** Baby Pink, Dusty Rose, Baby Blue, Mint Green, Lavender, Butter Yellow, Peach, Sage Green
- **Dark & Rich:** Wine, Navy Blue, Bottle Green, Purple, Red, Hot Pink

## Editing the site

Everything lives in `index.html`. Product photos are in `img/`, one per product and shade, named `product-shade.webp` (for example `scr-navy.webp`, `mask-baby-pink.webp`). The photo changes with the shade a customer picks. Near the top of the `<script>` block:

- `WA`: the WhatsApp number orders go to
- `COLORS`: shade names and swatch colours
- `GROUPS`: which shades belong to Neutral, Pastel and Dark & Rich
- `CATS`: shop categories
- `PRODUCTS`: names, sizes, prices and descriptions
- `REVIEWS`: add real customer reviews here, e.g. `{text: "So soft!", name: "Priya, Chennai"}`

The FAQ and the shipping, return, privacy and terms text are in the `FAQ` and `POLICY` objects in the same script.

Colours: Ivory `#FBF8F2` (60%), Sage Mist `#DDE6D7` (25%), Deep Olive `#3F4A3B` (10%), Blush `#EBC4C0` (5%).

## Contact

- Email: styleheaven0807@gmail.com
- Phone / WhatsApp: +91 80562 21231
- Instagram: [@style_.heaven_](https://www.instagram.com/style_.heaven_/)

## Home page banner

The strip under the header loops through every product in `PRODUCTS` automatically (see `bannerHtml()` in `index.html`). Add or remove a product in `PRODUCTS` and the banner updates. It pauses on hover, focus and touch, and becomes a normal swipeable row for people who prefer reduced motion.
