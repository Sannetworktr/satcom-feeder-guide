
SATCOM Feeder Guide
Share decoded aviation satellite observations that you are authorized to receive and redistribute.

Set up your station
Use an authorized reception and decoding setup compatible with your source. Normalize only the approved fields into the snapshot below. Preserve timestamps and the actual received frequency in hertz. The current ingest validator accepts frequencies from 1 to 13 GHz.
Sign in to SAN Network and open the member API Center. Create a key scoped to satcom.
Send an initial batch of real observations using the endpoint below. Note the returned station ID and claim it in the member panel.
Check SAN Network coverage and stations. Refresh the page and select the matching feed.
Send data
Endpoint POST https://www.sannetwork.net/api/contribute/satcom

Content type application/json

Supply the key through the X-Ingest-Key request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

Payload structure
The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

{"now":0,"messages":[{"timestamp":0,"frequency":1500000000,"protocol":"SATCOM"}]}
The server accepts at most 100 recent messages in a JSON payload of up to 128 KiB. Do not submit messages your decoder flags as invalid.

Upload your own file after setting SAN_INGEST_KEY securely.

curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@satcom.json' \
  'https://www.sannetwork.net/api/contribute/satcom'
Verify and troubleshoot
Confirm permission for the specific source and output before submitting. Keep private communications and payload text out of the feed unless explicitly authorized. An accepted SATCOM report is communications data and does not establish satellite ADS-B coverage.

A successful response includes ok: true and stationId. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.





