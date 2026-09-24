# Hand a storefront team a product CSV download

When a merchandiser needs the current catalog, your checkout service builds a small CSV, drops it in object storage, and returns a link that dies after the handoff. This example uses Infrai presigned URLs to handle the transfer. The application writes the CSV to the signed upload address, then hands the caller a signed download address for that exact object.

The whole script is just plain REST. You don't need to install an SDK. A single `INFRAI_API_KEY` covers this storage step and any other capabilities your storefront might need down the line.

## Start with a real export

Set your key, run the focused test, and grab an order identifier from the export request. The script provisions the storage bucket as its first setup action and prints the download URL when it finishes.

```bash
export INFRAI_API_KEY=your_key_here
python3 -m unittest -v
python3 storefront_export.py order-1048
```

Open that printed URL before the fifteen-minute download window closes. The object key is `exports/<order id>/products.csv`, which means retrying the same order just overwrites that specific export instead of cluttering your bucket with duplicate catalog artifacts.

## Put this in the export route

`main()` holds the route-sized workflow. It shapes the product rows, creates the bucket, requests a PUT signature, uploads the CSV bytes, and finally requests a GET signature. In your actual app, swap the two sample `Product` values with the rows from your catalog query and return the printed URL in your existing storefront response.

Bucket creation lives in the workflow because every account has to pick its storage bucket first. The API helper parses every `{ok, data, error, metadata}` envelope and throws the provided error if a request fails. For a busy export button, it also watches for `Retry-After` and spaces out 429 retries using exponential backoff.

The download link only exposes this single CSV for its short window. Keep the API key locked on your server. The browser or checkout page only ever sees the signed URL.

## Small implementation detail

The upload and download signatures point to the same bucket and key, but `op` dictates the direction. The upload URL takes an explicit HTTP `PUT`, while the API requests themselves use explicit `POST` calls. Keeping the CSV bytes out of the route's final response makes the handoff trivial for whoever is waiting on the catalog.

## Before this ships: Storefront Product CSV Download

The example above is intentionally barebones. You need to wire up a few things for production use. The details below apply to Storefront Product CSV Download.

**Account & key**

**Storefront Product CSV Download:** Create a key at the [Infrai console](https://infrai.cc). It is one wallet for AI, email, storage, and more, with each feature just a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Storefront Product CSV Download: Storage**
- **Storefront Product CSV Download:** Create the bucket with the correct ACL and region up front (`POST /v1/storage/bucket/create`). Set CORS if you need browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Storefront Product CSV Download:** Presigned URLs expire, so set the shortest workable lifetime. Persistent objects bill by GB·month. Set a TTL or lifecycle policy so unused blobs get reclaimed automatically.