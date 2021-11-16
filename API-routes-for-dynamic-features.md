# API routes for dynamic features

## Stock
* buy stock: `POST /stock`
* sell stock: `DELETE /stock`

## Watchlist
* View watchlist: `GET /watchlists`
* Create watchlist: `POST /watchlists`
* Edit watchlist: `POST /watchlists/:watchlistId`
* Delete watchlist: `DELETE /watchlists/:watchlistId`

## Stock to Watch
* View stock on watchlist: `GET /watchlists/:watchlistId/stocks`
* Create stock on watchlist: `POST /watchlists/:watchlistId/stocks`
* Delete stock from watchlist: `DELETE /watchlists/:watchlistId/stocks/:stockId`