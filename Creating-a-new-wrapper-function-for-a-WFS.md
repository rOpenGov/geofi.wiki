## Quick start

In a nutshell, the steps in creating a new wrapper function are the following (for details, see below):

1. Add WFS specifications in the `wfs_providers.yml` yaml file (If not present there already).
2. Create mock test data for the wrapper function.
3. Crete tests for the wrapper function.
4. Implement the wrapper function.

## Details

### 1. Add WFS specifications

In `geofi`'s context each WFS to be wrapped requires at least the following three specifications that the developer needs to know in beforehand:

1. WFS URL
2. WFS service version
3. WFS feature layer name

1 and 2 are defined in [wfs_providers.yml yaml file](https://github.com/rOpenGov/geofi/blob/master/inst/extdata/wfs_providers.yaml). The reason for this is that this way it is possible to see, with a single glance, which WFS providers are already in use in `geofi`. Hopefully, this will make it easier to maintain the WFS sources as they are defined only once. All data defined in the yaml file are internally available through an environment `geofi:::wfs_providers`.

3 on the other hand is defined in the actual wrapper function and needs to provided as an argument to `get_wfs_layer()`.

### 2. Create tests

While developing `geofi`, we strive to adhere to the best practices of [TDD](https://en.wikipedia.org/wiki/Test-driven_development) (Test Driven Development) meaning that for each new functionality we write tests first followed by code that passes the tests. Ideally, severe enough bugs should be turned into test cases as well. 

The fact that `geofi` is an API package (i.e. it's main function is to fetch data over network) implies few things for writing tests. 

First, we do not want to test the structure of data as such, but accept data as it is returned from the source. A notable exception here is that we *might* want to let the user know (through warnings) if no data at all is returned either because of user's query parameters or a (temporary) glitch on the server side. We do, however, want to test that the data is returned (by our own code) in expected data structures. For example, if we're developing a wrapper for a WFS that provides the spatial location of toilets in Helsinki, we do not test what (but we might test that some) data is returned and that it is properly transformed into a `sf` object. 

Second, we do not actually test against any live APIs (e.g. WFSs). APIs can be temporarily down, network conditions are volatile or could be blocked completely (e.g. by an organization's firewall), and in such conditions tests would often fail. More over and as mentioned above, we are not interested in testing the structure and availability of the data, but rather what our code is doing within the confines of our package. Instead of testing against a live API, we use [mock](https://stackoverflow.com/questions/2665812/what-is-mocking) data in tests using [httptest](https://enpiar.com/r/httptest/) package which

> provides multiple contexts that mock the network connection and tools for recording real requests for future offline use as fixtures 

In simpler terms, we use `httptest` to record both *requests to* and *responses from* an API (e.g. a WFS) and store them for later (offline) use. 

#### A. Create mock test data

The first thing you need to know is what you want to get out of the API (see [1. Add WFS specifications](https://github.com/rOpenGov/geofi/wiki/Creating-a-new-wrapper-function-for-a-WFS#1-add-wfs-specifications) above. Once you have a working URL pointing to the data you want to retrieve, 

Once you created the mock test data (fixtures), remember to commit them into git. Otherwise the tests will fail on other machines that do not have the data.

#### B. Create actual tests



### 4. Implement the wrapper function

The basic design principle in `geofi` is that each feature layer (i.e. data layer) available through a specific WFS has a single wrapper function prefixed with `get_`.