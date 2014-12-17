To publish the following is required.

1. Check in changes to templates in ```master``` branch in [aspnet_vnext_samples](https://github.com/ligershark/aspnet_vnext_samples)
1. Merge changes from ```master``` to ```release``` branch in [aspnet_vnext_samples](https://github.com/ligershark/aspnet_vnext_samples)
1. Update version in ```packages.json``` using the ```npm version``` tool
1. Check in changes to ```master``` branch for [generator-aspnet](https://github.com/ligershark/generator-aspnet)
1. Check in changes to ```release``` branch for [generator-aspnet](https://github.com/ligershark/generator-aspnet)
 1. This will trigger a build in [travis](https://travis-ci.org/ligershark/generator-aspnet) to publish to [npmjs.org](https://www.npmjs.org/package/generator-aspnet) 