# QuickBite Food Ordering Website

A responsive food-ordering storefront demo built with HTML, CSS and vanilla JavaScript.

## Run locally with Docker

1. Install and start Docker Desktop.
2. Open a terminal in this project folder.
3. Build the image:

   ```bash
   docker build -t quickbite-food .
   ```

4. Run the container:

   ```bash
   docker run -d --name quickbite-container -p 8081:80 quickbite-food
   ```

5. Open http://localhost:8081

If port 8081 is already in use, replace the first port with another available port, for example `8082:80`.

## Useful commands

```bash
docker ps
docker logs quickbite-container
docker stop quickbite-container
docker start quickbite-container
docker rm -f quickbite-container
```

To rebuild after editing `index.html`, stop and remove the old container, rebuild, then run again:

```bash
docker rm -f quickbite-container
docker build -t quickbite-food .
docker run -d --name quickbite-container -p 8081:80 quickbite-food
```

## Included features

- Responsive restaurant storefront
- Product categories, search and sorting
- Cart with quantity controls and automatic totals
- Delivery fee calculation (free over ₱799)
- Checkout form and demo order confirmation

## Important limitations

This is a front-end demonstration. Cart data is kept in browser memory and resets on refresh. Checkout does not save orders to a database, send notifications, or collect payments. For a real business, add a secure backend, database, order management, and a supported payment gateway. Never collect or store payment credentials directly in this static page.
