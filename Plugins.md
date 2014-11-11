A control acts as a container, it simply contains generic properties that control how it should be rendered (see [[Control-Properties]]). It does however also have a plugin bound to it that determines the function of the control. One plugin could make it act as a simple text container while another could render charts, it's all up to the developer. 

TemplateEngine comes bundled with a few plugins that perform common functions such as placing text, embedding video and so on but that doesn't stop you from creating your own plugins.

Simply follow the steps below to add your own creation!

###Preplanning
  1. Decide on what your control should do
  1. Decide on a name
  1. Decide on the category - Is it a generic control? Navigation? Social media? You can use any name but the following already exist and can be used:
    - Basic
    - Navigation
    - SocialMedia

###Create files
  1. Place your code under TemplateEngine/Controller/ControlPlugin/__{CATEGORYNAME}__/__{CONTROLNAME}__.js
  1. ---