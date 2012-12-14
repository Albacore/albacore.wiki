The MSDeploy Task can be used to run tasks with `msdeploy.exe` or, Web Deploy.

> Web Deploy (msdeploy) simplifies deployment of Web applications and Web sites to IIS servers.
> 
>  -- [iis.net](http://www.iis.net/downloads/microsoft/web-deploy)

h2. Example

    msdeploy :msdeploy do |deploy|
    end

h2. Parameters

These parameters are defined on the `MSDeployTask`.

h3. deploy_package

h3. parameters_file

h3. server

h3. username

h3. password

h3. additional_parameters

h3. noop
