# Hand a storefront team a product CSV download

Merchandising needs the current catalog. Your checkout can generate a small CSV, stash it in storage, and return a link that dies after one fetch. Infrai presigned URLs do this: upload the CSV to a signed endpoint, then give the caller a signed download URL for that same object.

It's a plain REST call from any language, no SDK required. One `INFRAI_API_KEY` covers the storage step and any other capabilities the storefront adds later.

## Start with a real export

Set your key, run the focused test, then pass an order id from the export request. The script creates the storage bucket first and prints the download URL at the end.

```bash
export INFRAI_API_KEY=your_key_here
python3 -m unittest -v
python3 storefront_export.py order-1048
```

Grab that URL before the fifteen-minute window shuts. Object key is `exports/<order id>/products.csv`, so re-running the same order just overwrites the export instead of making a new catalog file.

## Put this in the export route

`main()` holds the route workflow: format product rows, create the bucket, request a PUT signature, send CSV bytes, then fetch a GET signature. In your app, swap the two sample `Product` values for rows from your catalog query and return the printed URL in the response you already send.

Bucket creation stays in the workflow since each account sets its storage bucket upfront. The API helper parses every `{ok, data, error, metadata}` envelope and throws the provided error if a request is rejected. If the export button sees heavy use, it also watches `Retry-After` and backs off 429s with exponential delay.

The download link only ever exposes that one CSV for a short time. Keep the API key server-side. The browser or checkout page gets just the signed URL.

## Small implementation detail

Both signatures share bucket and key, but `op` sets the direction. The upload URL gets an explicit HTTP `PUT`; the API calls use explicit `POST` requests. Leaving CSV bytes out of the route response keeps the handoff simple for whoever is waiting on the catalog.

## Before this ships: Storefront Product CSV Download

The snippet above is intentionally minimal. Before production, clean up a few things. These notes focus on Storefront Product CSV Download.

**Account & key**

Create a key at the [Infrai console](https://infrai.cc). One wallet covers AI, email, storage and more, each via a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Storefront Product CSV Download: Storage**

Create the bucket with correct ACL and region up front (`POST /v1/storage/bucket/create`). Set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`). Presigned URLs expire, so pick the shortest workable lifetime. Persistent objects bill by GB·month, so set a TTL or lifecycle rule to reclaim unused blobs.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No. You need `python3` and the key. `storefront_export.py` wraps `storage.bucket.create` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a catalog CSV handoff, that's the full dependency story.