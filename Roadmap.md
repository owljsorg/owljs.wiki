The first thing I wan't to change - the name of the project. If you have any ideas please write me.

The upcoming changes in the project:

1. The view part will be moved to the separate project to make library more flexible, currently it is already possible to use React or any other view library instead of default one.

2. Model events should be simplified - 'change:key' should be removed, Model.on('change', function(){}) should become Model.onChange(function(){}).

3. Models should have integration with socket.io.