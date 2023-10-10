It is recommended to read the [IEML](https://github.com/Hedgehogo/IEML.io) specification and to consult the [option-result-cpp](https://github.com/Hedgehogo/option-result-cpp) library before reading the guides.

# Basics
## Minimum working example code.

```cpp
#include <iostream>
#include <IEML/node/Node/Node.hpp>
#include <IEML/print/print.hpp>

int main() {
	ieml::String input{"key: - 15"}
	ieml::Node node{ieml::from(input)};
	std::cout << node.get_as<double>("key", 0, ieml::clear).except();
}
```

## How do I download a document?
To do this, use the `ieml::from()` or `ieml::from_file()` function. They both return `ieml::Node`. Both optionally take an anchor list as the second argument. 

`ieml::from()` takes a string-document as the first argument. If it fails it throws a `FailedParseException`. 

Example:

```cpp
ieml::Node node{ieml::from("key: 10")};
```

`ieml::from_file()` takes the path to the file as the first argument. If it fails it throws a `FailedParseException`. If the file could not be read it throws `FailedReadFileException`.

Example:

```cpp
ieml::Node node{ieml::from_file("test.ieml")};
```

## How to get data from `ieml::Node`?
*Use the function `ieml::Node::as<T>()`.*

This function converts the Node to the desired type. It returns `ieml::TypeResult<T>`. This function is sufficient in most cases.

Example:

```cpp
ieml::Node node{ieml::from("10")};
std::cout << node.as<int>().except(); //10
```

***

*Use the `ieml::Node::get_clear()`.*

Returns the nearest child node, not the metadata type. Metadata types include tags, anchors, and files.

Examples:

```cpp
ieml::Node node{ieml::from("= tag: - 10")};
ieml::Node& clear{node.get_clear()}; //is a list type
```

***

*Use the `ieml::Node::operator[]()`.*

You can pass a string or a number to these functions to get a child node.
It returns `ieml::ListResult` or `ieml::MapResult`.

Examples:

```cpp
ieml::Node node{ieml::from("key: > Hello")};
std::cout << node["key"].except().as<std::string>().except(); //"Hello"
```
```cpp
ieml::Node node{ieml::from("- 23.7")};
std::cout << node[0].except().as<double>().except(); //23.7
```

***

*Use the `ieml::Node::at()` function.*

Combines functions `ieml::Node::get_clear()` and `ieml::Node::operator[]()`. Calls `ieml::Node::get_clear()` before calling `ieml::Node::operator[]()`.

Example:

```cpp
ieml::Node node{ieml::from("= tag: key: > Hello")};
std::cout << node.at("key").except().as<std::string>().except(); //"Hello"
```

***

*Use the `ieml::Node::get()` function to query a node for a specific path*

Accepts strings, numbers, and `ieml::clear`, to call functions `ieml::Node::at()` and `ieml::Node::get_clear()`. Then returns the result of their call in argument order. It returns `ieml::GetResult`.

Example:

```cpp
ieml::String input{"key: - = tag: 15"}
ieml::Node node{ieml::from(input)};
std::cout << node.get("key", 0, ieml::clear).except().as<double>().except(); //15
```

***

*Use the `ieml::Node::get_as<T>()` function.*

Combines functions `ieml::Node::get()` and `ieml::Node::as<T>()`. Calls `ieml::Node::get()` before calling `ieml::Node::as<T>()`. It returns `ieml::GetAsResult`.

Example:

```cpp
ieml::String input{"key: - = tag: 15"}
ieml::Node node{ieml::from(input)};
std::cout << node.get_as<double>("key", 0, ieml::clear).except(); //15
```

***

*Use `ieml::Node::get_tag()`, `ieml::Node::get_file_path()`and `ieml::Node::get_anchor_name()` to get metadata.*

These functions return `orl::Option`, containing the relevant data in case the Node has these metadata.

Example:

```cpp
ieml::Node node{ieml::from("&anchor 15")};
std::cout << node.get_anchor_name().except(); //"anchor"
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
std::cout << node.is_raw(); //true
```

***

*Get the type with `ieml::Node::get_type()`.*

Example:

```cpp
ieml::Node node{ieml::from("15")};
std::cout << node.get_type() == ieml::NodeType::Raw; //true
```

***

*Use the functions `ieml::Node::is_with_tag()`, `ieml::Node::is_file()`, `ieml::Node::is_take_anchor()` and `ieml::Node::is_get_anchor()` to see if ieml::Node has the metadata needed.*

Example:

```cpp
ieml::Node node{ieml::from("&a 15")};
std::cout << node.is_take_anchor(); //true
```

## Can I make the function `ieml::Node::as<T>()` know how to convert to my type?
Yes, you can. To do that, you have to specialize the structure `ieml::Decode<C, T>` for your type, giving it a static function `decode()` that takes a constant reference to `ieml::Node` as argument and has a `ieml::Option<T>` as the return value.

Example:

```cpp
struct Vec2 {
	float x;
	float y;
}

template<>
struct ieml::Decode<char, Vec2> {
	static ieml::Option<Vec2> decode(const ieml::Node& node) {
		return {{
			node.get_as<float>("x").except(),
			node.get_as<float>("y").except(),
		}};
	}
};
```