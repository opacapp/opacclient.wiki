Changes on `de.geeksfactory.opacclient.apis.OpacApi` are listed here.

## v2.0.18
_Backwards-compatible changes only._
* `AccountData` got new optional field for pending fees.

## v2.0.7
_Backwards-compatible changes only._
* `Library` got new optional field `long[2] geo` with latitude and longitude of the library's town
* `SearchResult` got new optional field `status` of new enum type `status` 
* `OpacApi.KEY_SEARCH_QUERY_BARCODE` added
* (API implementation `Bond26` renamed to `Bibliotheca`, `OCLC2011` to `SISIS`)

## v2.0.6
_Backwards-incompatible changes!_
* `OpacApi.search` and `OpacApi.searchGetPage` now return new Type [SearchRequestResult](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchRequestResult.html)
* `OpacApi.getResults` is no longer needed since this information is now stored in `SearchRequestResult` and thus removed.
* Added new method: `OpacApi.filterResults`. Just return `null`.

## v2.0.4
_Backwards-incompatible changes!_
* Added new feature support API: [OpacApi](http://opacapp.de/doc/de/geeksfactory/opacclient/apis/OpacApi.html).getSupportFlags(), `OpacApi.isAccountExtendable` is now deprecated
* Added new method: `OpacApi.prolongAll`

## v2.0.3
_Backwards-incompatible changes!_
* Added enum [SearchResult.MediaType](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchResult.MediaType.html)
* Changed [corresponding methods](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchResult.html#SearchResult(de.geeksfactory.opacclient.objects.SearchResult.MediaType, int, java.lang.String) in [SearchResult](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchResult.html)

## v2.0.0
_Backwards-incompatible changes!_
* All new API definition