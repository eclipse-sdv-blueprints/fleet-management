# Current Limitations

## Vehicles

* The server uses a time range of [-1y, now] for retrieving vehicle data. This means that no data will be
  included from vehicles that have not reported any metadata during that period. Note that with the default
  setup, this will not be an issue, because all vehicles are configured to report metadata every few seconds.

## Vehicle Positions

* _datetype_: The server supports the `received` type only. Specifying the `created` type yields a 400 response.

## Vehicle Statuses

* _datetype_: The server supports the `received` type only. Specifying the `created` type yields a 400 response.
* _contentFilter_: The server supports the `SNAPSHOT` content only. Specifying any other type yields a 400 response.
