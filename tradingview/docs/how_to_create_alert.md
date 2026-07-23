# How to create an alert from a TradingView Pine Script

This short guide shows how to create an alert (webhook) from one of the Pine scripts in this repo.

1. Open the indicator/strategy in TradingView and add it to the chart.
2. Click the 'Alerts' (clock) icon in the right toolbar and choose 'Create Alert'.
3. In the 'Condition' dropdown select the script and the alert condition (e.g., "Buy Signal").
4. For 'Alert Actions' enable 'Webhook URL' and paste your receiver endpoint (e.g., https://example.com/webhook).
5. In the 'Message' field paste a JSON payload (examples are under tradingview/templates/alert_payloads.json). Example:

{"type":"signal","strategy":"EMA+RSI","action":"buy","symbol":"{{ticker}}","time":"{{time}}","price":"{{close}}"}

6. Create the alert. TradingView will POST the message to your webhook when the alert fires.

Security & notes:
- Use HTTPS for webhook endpoints and validate incoming requests.
- Consider HMAC signatures or IP allowlists for verification.
- Test alerts with paper mode or a testing endpoint (requestbin or ngrok).
