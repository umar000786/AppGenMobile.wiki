var applicationService = (function () {
	return {
		getApplicationSetting: function (item) {
			return $.when(request.sendGetRequest(utility.get_application_setting, item, utility.base_url_api));
		},

		getApplicationFeature: function (item) {
			return $.when(request.sendGetRequest(utility.get_feature_App, item, utility.base_url_api));	
		},

		getApplicationCarousel: function (item) {
			return $.when(request.sendGetRequest(utility.get_app_slider, item, utility.base_url_api));
		},

		getApplicationPost: function (item) {
			return $.when(request.sendGetRequest(utility.get_all_post, item, utility.base_url_api));	
		},

		getApplicationPostDescription: function (item) {
			return $.when(request.sendGetRequest(utility.get_post_description, item, utility.base_url_api));
		},

		getApplicationgWallpaper: function (item) {
			return $.when( request.sendGetRequest(utility.get_wallpaper, item, utility.base_url_api))
		},

		getApplicationPostByCategory: function (item) {
			return $.when( request.sendGetRequest(utility.get_post_by_sub_category, item, utility.base_url_api))
		},
	}
}());
