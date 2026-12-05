# Product images

Put optimized WebP product photos in this folder, next to `index.html`'s `assets/` path.

The PRODUCTS list in `index.html` currently points every item at `assets/placeholder.webp`. After you add a file, update that product's `image` field to match the filename, for example:

    image:"assets/t01-sunglasses-cat-tee.webp"

Suggested filenames (id + short slug):

| id  | suggested file                      | product              |
|-----|-------------------------------------|----------------------|
| T01 | t01-sunglasses-cat-tee.webp         | Sunglasses Cat Tee   |
| T02 | t02-headphones-puppy-tee.webp       | Headphones Puppy Tee |
| T03 | t03-winking-panda-tee.webp          | Winking Panda Tee    |
| T04 | t04-powerpuff-trio-tee.webp         | Powerpuff Trio Tee   |
| T05 | t05-angry-cat-tee.webp              | Angry Cat Tee        |
| T06 | t06-bamboo-panda-tee.webp           | Bamboo Panda Tee     |
| T07 | t07-heart-trio-tee.webp             | Heart Trio Tee       |
| T08 | t08-pikachu-tee.webp                | Pikachu Tee          |
| T09 | t09-pochacco-tee.webp               | Pochacco Tee         |
| T10 | t10-kuromi-tee.webp                 | Kuromi Tee           |
| T11 | t11-dont-mess-tee.webp              | Don't Mess Tee       |
| T12 | t12-bunny-tee.webp                  | Bunny Tee            |
| H01 | h01-puppy-couple-hoodie.webp        | Puppy Couple Hoodie  |
| H02 | h02-heart-trio-hoodie.webp          | Heart Trio Hoodie    |
| H03 | h03-puppy-hoodie-black.webp         | PUPPY Hoodie Black   |
| H04 | h04-puppy-hoodie-purple.webp        | PUPPY Hoodie Purple  |
| C01 | c01-pink-crop-polo.webp             | Pink Crop Polo       |
| C02 | c02-purple-crop-polo.webp           | Purple Crop Polo     |
| C03 | c03-sky-blue-crop-polo.webp         | Sky Blue Crop Polo   |
| C04 | c04-red-crop-polo.webp              | Red Crop Polo        |

Until a real image is in place, the site shows an inline dark placeholder (`#1a1a1a` with the product name in white). Do not use an external placeholder service.

After changing images, commit and push to `main`. GitHub Pages will rebuild from the branch root.
