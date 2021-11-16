## Stock
* View stock: `GET /portfolio`
* Buy stock: `POST /portfolio`
* Sell stock: `DELETE /portfolio/:ticker`

## Watchlist
* View watchlist: `GET /watchlists`
* Create watchlist: `POST /watchlists`
* Edit watchlist: `POST /watchlists/:watchlistId`
* Delete watchlist: `DELETE /watchlists/:watchlistId`

## Stock to Watch
* View stock on watchlist: `GET /watchlists/:watchlistId/stocks`
* Create stock on watchlist: `POST /watchlists/:watchlistId/stocks`
* Delete stock from watchlist: `DELETE /watchlists/:watchlistId/stocks/:ticker`