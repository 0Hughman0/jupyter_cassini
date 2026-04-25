# Collab Notes

So Context wants a contents manager that does a bunch of things

At the moment I can only access the default IManager of contents.

When context is initialised it asks the conents IManager for a shared model factory...

There isn't one define there, so then the model factory for ICodeModel.createNew is called

but without the sharedModel, which means it will never be in collaborative mode.

It doesn't look to me like RTC provides an alternative to the contents IManager, so I'm a bit confused how they inject this functionality?

... ok, it looks like the normal contents manager takes this parameter contentsProviderID when looking for the sharedModel factory.

Here:

https://github.com/jupyterlab/jupyter-collaboration/blob/73aa34bc36b62fd3b47a8bab3192ab3f0a000bee/packages/docprovider-extension/src/filebrowser.ts#L118

We see that the RTC sets the ID to 'rtc'

So we can just pass 'rtc' as the contentProviderID in the paramters for Context if the RTC extension is available.

... This seems to kinda work but has some bugs.