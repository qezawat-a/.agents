---
name: bitunix-debugging
description: Verify any Bitunix Futures API call (REST or WebSocket) against the official exchange docs — endpoint paths, HTTP methods, request/response/push parameter names, types, required flags, enum values, rate limits, error codes, signing, liquidation/tiered risk limits, order units and the four TP/SL methods. Use before writing or debugging Bitunix trading code.
provider: Bitunix
---

# Bitunix Futures API — Official Reference

Generated from the official Bitunix documentation on 2026-11-23. Base URL: `https://fapi.bitunix.com`. Source pages: 50.

The [Endpoint Index](#endpoint-index) below gives the HTTP method, path and rate limit for every endpoint; the full request / response / push parameter tables are in the per-category files under `references/` (see [html links](#reference-files)). Use both to verify agent-generated code before you call the API: if a parameter name, type or required flag differs from these links, fix the code.

> Parameter names, types, enum values and required flags are taken verbatim from the official docs. Do not invent alternatives.





# TPSL

CANCEL_TPSL: https://www.bitunix.com/api-docs/futures/tp_sl/cancel_tp_sl_order.html

GET_TPSL_HISTORY=https://www.bitunix.com/api-docs/futures/tp_sl/get_history_tp_sl_order.html

GET_PENDING_TPSL=https://www.bitunix.com/api-docs/futures/tp_sl/get_pending_tp_sl_order.html

MODIFY_POSITION_TPSL=https://www.bitunix.com/api-docs/futures/tp_sl/modify_position_tp_sl_order.html

MODIFY_TPSL=https://www.bitunix.com/api-docs/futures/tp_sl/modify_tp_sl_order.html

PLACE_POSITION_TPSL=https://www.bitunix.com/api-docs/futures/tp_sl/place_position_tp_sl_order.html

PLACE_TPSL:  https://www.bitunix.com/api-docs/futures/tp_sl/place_tp_sl_order.html


# changlog

https://www.bitunix.com/api-docs/futures/log/change_log.html


# Account

GET_LEVERAGE_MARGIN_MODE=https://www.bitunix.com/api-docs/futures/account/get_leverage_and_margin_mode.html

ADJUST_POSITION_MARGIN=https://www.bitunix.com/api-docs/futures/account/adjust_position_margin.html

CHANGE_LEVERAGE=https://www.bitunix.com/api-docs/futures/account/change_leverage.html

CHANGE_LEVERAGE_MODE=https://www.bitunix.com/api-docs/futures/account/change_margin_mode.html

CHANGE_POSITION_MODE=https://www.bitunix.com/api-docs/futures/account/change_position_mode.html

GET_TRADING_SETTINGS=https://www.bitunix.com/api-docs/futures/account/get_trading_settings.html

GET_SINGLE_ACCOUNT=https://www.bitunix.com/api-docs/futures/account/get_single_account.html


# COMMON

https://www.bitunix.com/api-docs/futures/common/sign.html

https://www.bitunix.com/api-docs/futures/common_introduction.html



# ERROR_CODE

https://www.bitunix.com/api-docs/futures/ErrorCode/error_code.html



# MARKET

https://www.bitunix.com/api-docs/futures/market/get_kline.html

https://www.bitunix.com/api-docs/futures/market/get_funding_rate.html

https://www.bitunix.com/api-docs/futures/market/get_funding_rate_history.html

https://www.bitunix.com/api-docs/futures/market/get_funding_rate_batch.html

https://www.bitunix.com/api-docs/futures/market/get_depth.html

https://www.bitunix.com/api-docs/futures/market/get_trading_pairs.html

https://www.bitunix.com/api-docs/futures/market/get_tickers.html


# POSITION

https://www.bitunix.com/api-docs/futures/position/get_position_tiers.html

https://www.bitunix.com/api-docs/futures/position/get_pending_positions.html

https://www.bitunix.com/api-docs/futures/position/get_history_positions.html


# TRADE

FLASHFCLOSE_POSITION=https://www.bitunix.com/api-docs/futures/trade/flash_close_position.html

CLOSE_ALL_POSITION=https://www.bitunix.com/api-docs/futures/trade/close_all_position.html

CANCEL_ALL_ORDERS=https://www.bitunix.com/api-docs/futures/trade/cancel_all_orders.html

CANCEL_ORDERS=https://www.bitunix.com/api-docs/futures/trade/cancel_orders.html

BATCH_ORDER=https://www.bitunix.com/api-docs/futures/trade/batch_order.html

GET_PENDING_ORDERS=https://www.bitunix.com/api-docs/futures/trade/get_pending_orders.html

GET_ORDER_DETAIL=https://www.bitunix.com/api-docs/futures/trade/get_order_detail.html

GET_HISTORY_ORDERS=https://www.bitunix.com/api-docs/futures/trade/get_history_orders.html

GET_HISTORY_TRADES=https://www.bitunix.com/api-docs/futures/trade/get_history_trades.html

PLACE_ORDER=https://www.bitunix.com/api-docs/futures/trade/place_order.html

MODIFY_ORDER=https://www.bitunix.com/api-docs/futures/trade/modify_order.html


# WEBSOCKET

https://websocket.org/reference/websocket-api?utm_source=academy&utm_medium=inline_link#key-benefits

https://www.bitunix.com/api-docs/futures/websocket/prepare/WebSocket.html

https://www.bitunix.com/api-docs/futures/websocket/private/Balance%20Channel.html

https://www.bitunix.com/api-docs/futures/websocket/private/Tp%20Sl%20Channel.html

https://www.bitunix.com/api-docs/futures/websocket/private/Position%20Channel.html

https://www.bitunix.com/api-docs/futures/websocket/private/Order%20Channel.html

https://www.bitunix.com/api-docs/futures/websocket/public/depth%20channel.html

https://www.bitunix.com/api-docs/futures/websocket/public/Tickers%20Channel.html

https://www.bitunix.com/api-docs/futures/websocket/public/Ticker%20Channel.html

https://www.bitunix.com/api-docs/futures/websocket/public/MarketPrice%20Channel.html

https://www.bitunix.com/api-docs/futures/websocket/public/kline%20channel.html

https://www.bitunix.com/api-docs/futures/websocket/public/Trade%20Channel.html


# 4_TPSL

FOUR_TPSL=https://www.bitunix.com/hub/academy/essential-beginners-guide/futures-trading-guide/bitunix-futures-positions-guide-to-four-tp-sl-methods



# ORDER_UNIT

Order_unit_calculator=https://www.bitunix.com/hub/helpcenter/article/explanation-of-the-order-units-in-futures-trading?id=170


# LIQ


LIQ_MECHANISM_TIERED_RISK_LIMIT=https://support.bitunix.com/hc/en-us/articles/32152530856601-Bitunix-Futures-Liquidation-Mechanism-and-Tiered-Risk-Limit
