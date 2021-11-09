# What are extensions?

For `lexpp` extensions are special headers which are optional. You can get them from the [extensions/](https://github.com/Jaysmito101/lexpp/tree/master/extensions) folder.

Extensions add special functionality to `lexpp`.

All extensions are header only too and work the same way `lexpp.h` does.

You need to define `LEXPP_IMPLEMENTATION` before including any extension like you do with `lexpp.h`.

# What Extensions are there ? What can they do ?

Here is a list of all existing extensions( also some that will be added very soon ) and what they can do : 

- [x] [syntax_parser.h](https://github.com/Jaysmito101/lexpp/blob/master/extensions/syntax_parser.h) ([Docs](https://github.com/Jaysmito101/lexpp/wiki/Syntax-Parser-Extension)) - This can tokenize the source code of any programming language into tokens which are customizable. 
- [x] [xml_parser.h](https://github.com/Jaysmito101/lexpp/blob/master/extensions/xml_parser.h) ([Docs](https://github.com/Jaysmito101/lexpp/wiki/XML-Parser)) - Parse XML Files
- [ ] json_parser.h - Parse JSON Files
- [ ] html_parser.h - Parse HTML
- [ ] ip_parser.h - Parse IP Addresses from a list (text format)
- [ ] More are coming soon.