It is recommended to read the [IEML](https://github.com/Hedgehogo/IEML.io) specification before reading the guides.

# Basics
## Minimum working example code.
```cpp
#include <iostream>
#include <IEML/node/Node/Node.hpp>
#include <IEML/print/print.hpp>

int main() {
	ieml::Node node{ieml::fromFile("test.ieml")};
	std::cout << node["second"][0].as<double>();
}
```

## How do I upload a document?
To do this, use the `ieml::from()` or `ieml::fromFile()` function. They both return ieml::Node. Both optionally take an anchor list as the second argument. 

`ieml::from()` takes a string-document as the first argument. If it fails it throws a `FailedParseException`. 

Example:
```cpp
ieml::Node node{ieml::from("key: 10")};
```

`ieml::fromFile()` takes the path to the file as the first argument. If it fails it throws a `FailedParseException`. If the file could not be read it throws `FailedReadFileException`.

Example:
```cpp
ieml::Node node{ieml::fromFile("test.ieml")};
```

## How to get data from `ieml::Node`?
*Use the function `ieml::Node::as<T>()`.*

This function converts the Node to the desired type. If it fails it throws a `FailedConvertDataException`. This function is sufficient in most cases.
There are also functions `ieml::Node::asOr<T>()` and `ieml::Node::asPtrOr<T>()`.

Example:
```cpp
ieml::Node node{ieml::from("10")};
std::cout << node.as<int>(); //10
```

***

*Use the `ieml::Node::operator[]()` or the `ieml::Node::at()` function.*

You can pass a string or a number to these functions to get a child node. If it fails it throws a `NodeAnotherTypeException`. 

Examples:
```cpp
ieml::Node node{ieml::from("key: > Hello")};
std::cout << node["key"].as<std::string>(); //Hello
```
```cpp
ieml::Node node{ieml::from("- 23.7")};
std::cout << node.at[0].as<double>(); //23.7
```

***

*Use `ieml::Node::getTag()`, `ieml::Node::getFilePath()`and `ieml::Node::getAnchorName()` to get metadata.
These functions return `std::optional`, containing the relevant data in case the Node has these characteristics.*

Example:
```cpp
ieml::Node node{ieml::from("&anchor 15")};
std::cout << node.getAnchorName().value(); //anchor
```

## How do I know if `ieml::Node` has the necessary data?
*Use `ieml::Node::is<ieml::NodeType>()`.*

This function will tell you if the ieml::Node belongs to one of the base types in IEML.
Numbers and Boolean values are Raw Data.

Example:
```cpp
ieml::Node node{ieml::from("15")};
std::cout << node.is<ieml::NodeType::Raw>(); //true
```

***

*Use shortcuts for `ieml::Node::is<ieml::NodeType>()` with appropriate names.*

Example:
```cpp
ieml::Node node{ieml::from("15")};
std::cout << node.isRaw(); //true
```

***

*Get the type with `ieml::Node::getType()`.*

Example:
```cpp
ieml::Node node{ieml::from("15")};
std::cout << node.getType() == ieml::NodeType::Raw; //true
```

***

*Use the functions `ieml::Node::isWithTag()`, `ieml::Node::isFile()`, `ieml::Node::isTakeAnchor()` and `ieml::Node::isGetAnchor()` to see if ieml::Node has the metadata needed.*

Example:
```cpp
ieml::Node node{ieml::from("15")};
std::cout << node.getType() == ieml::NodeType::Raw; //true
```

## Can I make the function `ieml::Node::as<T>()` know how to convert to my type?
Yes, you can. To do that, you have to specialize the structure `ieml::Decode<T>` for your type, giving it a static function decode() that takes a constant reference to ieml::Node as first argument, a reference to your type as second argument and has a bool as the return value.
The returned value indicates that the conversion was successful.

Example:
```cpp
struct Vec2 {
	float x;
	float y;
}

template <>
struct ieml::Decode<Vec2> {
	static bool decode(const ieml::Node& node, Vec2& vec2) {
		vec2 = Vec2{node["x"].as<float>(), node["y"].as<float>()};
		return true;
	}
};
```