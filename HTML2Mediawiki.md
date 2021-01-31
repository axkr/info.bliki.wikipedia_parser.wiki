# How to convert HTML to Mediawiki text

A simple `html` to `wiki` fragment looks like this:

```java
		HTML2WikiConverter conv = new HTML2WikiConverter();
		conv.setInputHTML("<b>hello<em>world</em></b>");
		String result = conv.toWiki(new ToWikipedia());
		assertEquals(result, "'''hello''world'''''");
```