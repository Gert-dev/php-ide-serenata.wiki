You can very easily start using the service by simply consuming the service in your package (see also the `package.json` and `Main.coffee` files of the packages listed above for an example). The service is a single exposed class, which is located in the [Service.coffee](https://github.com/Gert-dev/php-integrator-base/blob/master/lib/Service.coffee) file, along with docblocks explaining what they do and what they accept as parameters.

As the service allows fetching information about the code base, other packages can do all kinds of interesting things with it that brings Atom closer to an IDE for PHP, yet completely open-source. Here are some idea's of things that could be done with the service (besides what the existing packages listed above already do):
* [A project-wide symbol viewer that supports fuzzy matching on symbols (much like Atom's fuzzy file matcher)](https://github.com/Gert-dev/php-integrator-navigation/issues/23).
* A package listing all the classes implementing an interface, using a trait, or extending another class.
* A package performing a semantic lint on an entire project, showing various problems with each file in a navigatable list.
* An (UML?) class diagram builder that creates a visual representation of the relations between all classes in a code base (i.e. their implemented interfaces, base classes and traits).
* Most of the existing packages could use new improvements, contributions are most welcome.

## Notes
* Offsets passed to the service should be character offsets. The PHP side can actually work with both, but Atom's `TextBuffer` works primarily with character offsets.
* Offsets returned by the service are byte offsets. This is because the PHP parsing back end works with these and to cut down on code that needs to be Unicode-aware. The service provides the `getCharacterOffsetFromByteOffset` method to allow you to deal with conversion if necessary.