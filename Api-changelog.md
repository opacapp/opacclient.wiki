Backwards-incompatible changes on `de.geeksfactory.opacclient.apis.OpacApi` are listed here.

## v2.0.6
* `OpacApi.search` and `OpacApi.searchGetPage` now return new Type [SearchRequestResult](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchRequestResult.html)
* `OpacApi.getResults` is no longer needed since this information is now stored in `SearchRequestResult` and thus removed.
* Added new method: `OpacApi.filterResults`. Just return `null`.

## v2.0.4
* Added new feature support API: [OpacApi](http://opacapp.de/doc/de/geeksfactory/opacclient/apis/OpacApi.html).getSupportFlags(), `OpacApi.isAccountExtendable` is now deprecated
* Added new method: `OpacApi.prolongAll`

## v2.0.3
* Added enum [SearchResult.MediaType](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchResult.MediaType.html)
* Changed [corresponding methods](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchResult.html#SearchResult(de.geeksfactory.opacclient.objects.SearchResult.MediaType, int, java.lang.String) in [SearchResult](http://opacapp.de/doc/de/geeksfactory/opacclient/objects/SearchResult.html)

## v2.0.0
* API definitions