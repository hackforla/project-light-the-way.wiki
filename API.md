LTW API

> Services will only be accessed via angular service in controller.

## Example using Resource API Service.


```javascript
// Resource Controller
(function() {
  'use strict';

  // Resources controller
  angular
    .module('resources')
    .controller('ResourcesSearchController', ResourcesSearchController);

  ResourcesSearchController.$inject = ['ResourcesService']; // API Service connected

  function ResourcesSearchController(resources) { // service name shortened
    var vm = this;

    resources
      .searchResource(query) // search
      .get(onSuccess, onFail); // get call for /api/r/search/:query

  }
}());

```


```javascript
// Resources service used to communicate Resources REST endpoints
(function () {
  'use strict';

  angular
    .module('resources')
    .factory('ResourcesService', ResourcesService);

  ResourcesService.$inject = ['$resource'];

  function ResourcesService($resource) {

    var service = {
      getResource:getResource,
      searchResource:searchResource,
      getNew:getNew,
      getFeatured:getFeatured
    };

    return service;

    function getResource(id){
      return $resource('api/r/'+id);
    }

    function searchResource(query){
      return $resource('api/r/search/'+query);
    }

    function getNew(){
      return $resource('api/r/new');
    }

    function getFeatured(){
      return $resource('api/r/feat');
    }

  }
}());
```


### API URL
`/api`


**Resources**

New<br>
`/r/new`

Featured<br>
`/r/feat`

Search<br>
`/r/search/:query`

Featured<br>
`/r/search/:query/:page`

**Categories**

All<br>
`/c`

By Name<br>
`/c/:name`