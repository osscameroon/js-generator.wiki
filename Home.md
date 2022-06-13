# User Guide

Welcome to the jsgenerator wiki!

Here you'll know more how it works under the hood.

This project is built on top of [jsoup  library, a Java HTML parser](https://jsoup.org/) / [jsoup GitHub Repository](https://github.com/jhy/jsoup/). It's all about using Nodes to generate JavaScript. We invite you to have a look at how the [jsoup Node class](https://github.com/jhy/jsoup/blob/master/src/main/java/org/jsoup/nodes/Node.java) looks like.

The core method here is the method named **convert** of [ConvertService interface](https://github.com/osscameroon/js-generator/blob/example/src/main/java/com/osscameroon/jsgenerator/service/ConvertService.java) implemented by [ConvertServiceImpl class](https://github.com/osscameroon/js-generator/blob/example/src/main/java/com/osscameroon/jsgenerator/service/ConvertServiceImpl.java):

```java
    /**
     * Converts the Html string to Js string.
     *
     * @param content the Html string
     * @return a String Object containing Js
     *
     * @throws NoHTMLCodeException if content is null
     *
     */

    public String convert(String content) throws NoHTMLCodeException {

	if (content == null) {

	    throw new NoHTMLCodeException("There is no html content.");
	}

	if (content.isBlank()) {

	    throw new NoHTMLCodeException("The content has nothing to translate.");

	}

	Element htmlDoc = Jsoup.parse(content, "", Parser.xmlParser());

	/*
	 * trim() is added to delete leading and trailing space. Before adding that, the
	 * generated Js code contained these not important spaces. It was difficult to
	 * test this method.
	 */

	String result = parseElement(htmlDoc).trim();

	/*
	 * Without this line, the result of convert method with same parameter changed
	 * everytime if we used the same object to call this function. The result of
	 * convert with same parameter was constant if we used different objects. To
	 * avoid this issue, we were forced to create different objects but that's not
	 * how it should be done.
	 *
	 * Now, the program clears the list of used tags in order to always get an empty
	 * list when we call this method.
	 */
	usedTags.clear();

	return result;
    }

```

