A control is a container, it simply contains generic properties that define how the control should be rendered (see [[Control-Properties]]). It does however also have a plugin bound to it that determines the function of the control. One plugin could make it act as a simple text container while another could render charts, it's all up to the developer. 

TemplateEngine comes bundled with a few plugins that perform common functions such as placing text, embedding video and so on but that doesn't stop you from creating your own plugins.

Simply follow the steps below to add your own creation!

###Preplanning
  1. Decide on what your control should do
  1. Decide on a name
  1. Decide on a category - Is it a generic control? Navigation? Social media? You can use any name but the following already exist and can be used:
    - Basic
    - Navigation
    - SocialMedia

###Create files
  1. Add the control's code under _TemplateEngine / Controller / ControlPlugin /_ ___{CATEGORYNAME}___ _/_ ___{CONTROLNAME}.js___
  1. Add the control's view under _TemplateEngine / View / ControlPlugin /_ ___{CATEGORYNAME}___ _/_ ___{CONTROLNAME}.html___

### Define your Controller
You can place whatever you want in the code file, as long as you define a controller responsible for your control like so:

    angular
        .module("Cerberus.Tool.TemplateEngine")
        .controller("[YOURUNIQUECONTROLLERID]",
        [
	        "$scope",
	        function ($scope)
	        {
	        }
        ]);

Make sure you specify a unique controllerId as this will be used to identify your control and inject it. TemplateEngine uses namespaces (i.e. Cerberus.Tool.TemplateEngine.Controller.ControlPlugin.{CATEGORY}.{CONTROLNAME}) as identifiers but you are free to use your own.

###Register your control as available
The final step is to let both TemplateEngine and TemplateEditor know that your control exists. This step depends on the type of provider you are using for fetching templates.

  - __TemplateLocalStorageProvider:__ Add your control info to the collection returned by the GetControlPlugins method in _TemplateEngine/Service/TemplateLocalStorageProvider.js_. Make sure that the Id property is unique.
  - __TemplateRestProvider/[TemplateEngine.Backend](https://github.com/AgronKabashi/TemplateEngine.Backend) solution:__ Add your control info to the _Cerberus.TemplateEngine.ControlPlugin_ table