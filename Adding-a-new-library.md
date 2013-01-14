Thank you for being interested in implementing support for a library on your own :-) Please fork the repository, create a branch, do your magic and open a pull request (so I can merge it into my repository)! If you run into problems, feel free to contact me!

* **Opac systems already implemented:** Take a look at [[Supported library types]] and try to figure out if your library uses one of the systems listed over there. If this is the case, you only have to do the JSON configuration described below.
* **New Opac systems:** If it is not the case, you have to implement a new Java class, as described in the second section of this page.

## The JSON configuration
Every supported library is defined by a JSON file in `assets/bibs/` (btw, I have to fix all those German abbreviations in the code, please be patient, I'll doo). Those JSON files are structured like this example:

	{
	 "api": "oclc2011", 
	 "city": "Bonn", 
	 "data": {
	  "baseurl": "https://www.lib.bonn.de/webOPACClient", 
	  "information": "http://www.bonn.de/familie_gesellschaft_bildung_soziales/stadtbibliothek/zweigstellen/index.html?lang=de" 
	 }, 
	 "support": "Katalogsuche", 
	 "title": null
	}

* `api`: identifier of the library system, e.g. `bond26`, `oclc2011` or `zones22`
* `city`: town the library is located in, is used to arrange the libraries alphabetically
* `data`: Information the OPAC's implementation needs, at least:
 * `baseurl`: The OPAC's base url, without a trailing slash
 * `information`: An URL for information like opening hours. May be an absolute URL or a relative one, which (in the latter case) is simply appended to `baseurl`
* `support`: A string describing which parts of the OPAC are supported ("Search only", "Search and Account"), is shown in the list of libraries
* `title`: An additional name for the library, which is necessary if it is not the main public library in `city` (can be null). Shouldn't include the city's name because it normally is shown together with `city`.

## The OpacApi interface
If you have to implement a completely new library system, you have to create a new class in `de.geeksfactory.opacclient.apis`, implementing the interface `de.geeksfactory.opacclient.OpacApi`. It's methods are described below. You have to add your class in `de.geeksfactory.opacclient.OpacClient.getNewApi(…)` to make it known to the JSON parsing methods. You can take inspiration from the existing implementations located in the `apis` subpackage.

### de.geeksfactory.opacclient.apis.OpacApi

#### String[] getSearchFields()
Returns an array of search criterias which are supported by this OPAC and should be visible in the search activity. Can contain any combination of (Yeah, I'll fix the German leftovers):

    "titel", "verfasser", "schlag_a", "schlag_b", "zweigstelle", "isbn", "jahr", "notation", "interessenkreis", "verlag"

#### String[] getLast_error()
Sometimes if one of your methods fails and you return `null`, it makes sense to provide additional information. If the error occured in `search`, it is displayed to the user. There are also some special hooks (like `is_a_redirect` for `OCLC2011`) which activate certain methods in calling activities.

#### boolean isAccountSupported(Library library)
Returns whether account view is supported in the given library

#### boolean boolean isAccountExtendable()
Returns whether – if account view is not supported in the given library – there is an automatic mechanism to help implementing account support in this city. 

#### String getAccountExtendableInfo(Account accout)
Is called it `isAccountSupported()` returns `false` but `isAccountExtendable()` returns `true`. The return value is sent in a crash report which can be submitted by the user. It is currently implemented in `BOND26` and just returns the HTML of the OPAC's account page (with the user logged in).

#### SimpleDateFormat getDateFormat()
Returns the date format the OPAC uses for return dates.

#### void start()
Is called on application startup and you are free to call it in sour `search()` implementation or similar positions. It is commonly used to initialize a session. You must not rely on it being called and should check by yourself, whether it was already called (if your following calls require it). 

This function is always called from a background thread, you can use blocking network operations in it.

#### void init(Context context, Library library)
Is called whenever a new API object is created. The difference to `start` is that you can rely on it but **must not** use blocking network functions in it. I use it to initialize my `DefaultHTTPClient` and to store the context and library objects. The first is a valid context from the application, the latter the object of the library currently selected.

#### List<SearchResult> search(Bundle query)
Performs a catalogue search. The given Bundle contains the search criteria. See documentation on `SearchResult` for details.

This function is always called from a background thread, you can use blocking network operations in it.

#### List<SearchResult> searchGetPage(int page)
Get page `page` of the search performed last.

This function is always called from a background thread, you can use blocking network operations in it.

#### DetailledItem getResultById(String id)
Get details for the item with ID `id`.

This function is always called from a background thread, you can use blocking network operations in it. See documentation on `DetailledItem` for details.

#### DetailledItem getResult(int position)
Get details for the item at `position` from the last `search` or `searchGetPage` call. See documentation on `DetailledItem` for details.

This function is always called from a background thread, you can use blocking network operations in it.

#### boolean reservation(String zst, Account acc)
Perform a reservation on the item last shown with `getResultById` or `getResult` for Account `acc` and the point of presence `zst` (if applicable)

This function is always called from a background thread, you can use blocking network operations in it.

#### boolean prolong(String a)
Extend the lending period of the item identified by the given String (see `AccountData` documentation)

This function is always called from a background thread, you can use blocking network operations in it.

#### boolean cancel(String a)
Cancel a book reservation identified by the given String (see `AccountData` documentation)

This function is always called from a background thread, you can use blocking network operations in it.

#### AccountData account(Account acc)
Load account view (borrowed and reserved items, see `AccountData` documentation for details)

This function is always called from a background thread, you can use blocking network operations in it.



### de.geeksfactory.opacclient.objects.Account
### de.geeksfactory.opacclient.objects.AccountData
### de.geeksfactory.opacclient.objects.Detail
### de.geeksfactory.opacclient.objects.DetailledItem
### de.geeksfactory.opacclient.objects.Library
### de.geeksfactory.opacclient.objects.SearchResult
### de.geeksfactory.opacclient.objects.Starred