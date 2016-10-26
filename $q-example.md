
gentelellaControllers.controller('testController',['$http','$scope','$q',
    function($http,$scope,$q,bsLoadingOverlayService){
          var config = new Config();
          console.log("test ----1 ");
          /*
          $http.get(config.findAllCategory()).success(function(response){
              $scope.categorys = response;
          }).error(function(err){    console.log(err);   });
          */
          
          var promises = [];
          
          var promise1 = $http.get(config.findAllCategory()).success(function(response){
              $scope.categorys = response;
          }).error(function(err){    console.log(err);   });

          var promise2 = $http({
	  			url: config.findAll(),
	  			data: {},
	  			method: 'post',
	  			dataType: 'json'
	  	  }).success(function(res){
	  			$scope.results = res;
	  	  }).error(function(err){    console.log(err);   });
          /*
          httpPromise.then(function (response) {
        	  
	          $http.get(config.findAllCategory()).success(function(response){
	                  $scope.categorys = response;
	          }).error(function(err){    console.log(err);   });
        	  
          });
          */
          
          promises.push(promise1);
          promises.push(promise2);
          console.log("test ----3 a ");
          $q.all(promises);
          console.log("test ----3 b");
          $scope.change=function(){
        	console.log("----------- on change ---------");
  			$http.get(config.findCityByPro($scope.selectedprovince)).success(function(response){
  				$scope.citys = response;
  			}).error(function(err){    console.log(err);   });
  		 }
          console.log("test ----4");
}]);