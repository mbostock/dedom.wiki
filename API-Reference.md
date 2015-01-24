## Parsing

<a name="parse" href="#parse">#</a> dedom.<b>parse</b>(<i>html</i>)

Given an <i>HTML</i> string, returns a parsed <a href="#Document">document</a>.

## Serializing

<a name="serialize" href="#serialize">#</a> dedom.<b>serialize</b>(<i>document</i>)

Given a <i>document</i>, returns a serialized HTML string.

## DOM API

So far, only partial support for DOM Level 1 Core.

### Node

<a href="node_ELEMENT_NODE" href="#node_ELEMENT_NODE">#</a> Node.ELEMENT_NODE<br>
<a href="node_ATTRIBUTE_NODE" href="#node_ATTRIBUTE_NODE">#</a> Node.ATTRIBUTE_NODE<br>
<a href="node_TEXT_NODE" href="#node_TEXT_NODE">#</a> Node.TEXT_NODE<br>
<a href="node_CDATA_SECTION_NODE" href="#node_CDATA_SECTION_NODE">#</a> Node.CDATA_SECTION_NODE<br>
<a href="node_ENTITY_REFERENCE_NODE" href="#node_ENTITY_REFERENCE_NODE">#</a> Node.ENTITY_REFERENCE_NODE<br>
<a href="node_ENTITY_NODE" href="#node_ENTITY_NODE">#</a> Node.ENTITY_NODE<br>
<a href="node_PROCESSING_INSTRUCTION_NODE" href="#node_PROCESSING_INSTRUCTION_NODE">#</a> Node.PROCESSING_INSTRUCTION_NODE<br>
<a href="node_COMMENT_NODE" href="#node_COMMENT_NODE">#</a> Node.COMMENT_NODE<br>
<a href="node_DOCUMENT_NODE" href="#node_DOCUMENT_NODE">#</a> Node.DOCUMENT_NODE<br>
<a href="node_DOCUMENT_TYPE_NODE" href="#node_DOCUMENT_TYPE_NODE">#</a> Node.DOCUMENT_TYPE_NODE<br>
<a href="node_DOCUMENT_FRAGMENT_NODE" href="#node_DOCUMENT_FRAGMENT_NODE">#</a> Node.DOCUMENT_FRAGMENT_NODE<br>
<a href="node_NOTATION_NODE" href="#node_NOTATION_NODE">#</a> Node.NOTATION_NODE<br>

<a name="node_nodeName" href="#node_nodeName">#</a> node.<b>nodeName</b><br>
<a name="node_nodeValue" href="#node_nodeValue">#</a> node.<b>nodeValue</b><br>
<a name="node_nodeType" href="#node_nodeType">#</a> node.<b>nodeType</b><br>
<a name="node_parentNode" href="#node_parentNode">#</a> node.<b>parentNode</b><br>
<a name="node_childNodes" href="#node_childNodes">#</a> node.<b>childNodes</b><br>
<a name="node_firstChild" href="#node_firstChild">#</a> node.<b>firstChild</b><br>
<a name="node_lastChild" href="#node_lastChild">#</a> node.<b>lastChild</b><br>
<a name="node_previousSibling" href="#node_previousSibling">#</a> node.<b>previousSibling</b><br>
<a name="node_nextSibling" href="#node_nextSibling">#</a> node.<b>nextSibling</b><br>
<a name="node_attributes" href="#node_attributes">#</a> node.<b>attributes</b><br>
<a name="node_ownerDocument" href="#node_ownerDocument">#</a> node.<b>ownerDocument</b><br>

<a name="node_insertBefore" href="#node_insertBefore">#</a> node.<b>insertBefore</b>(<i>newChild</i>, <i>refChild</i>)<br>
<a name="node_replaceChild" href="#node_replaceChild">#</a> node.<b>replaceChild</b>(<i>newChild</i>, <i>oldChild</i>)<br>
<a name="node_removeChild" href="#node_removeChild">#</a> node.<b>removeChild</b>(<i>oldChild</i>)<br>
<a name="node_appendChild" href="#node_appendChild">#</a> node.<b>appendChild</b>(<i>newChild</i>)<br>
<a name="node_hasChildNodes" href="#node_hasChildNodes">#</a> node.<b>hasChildNodes</b>()<br>
<a name="node_cloneNode" href="#node_cloneNode">#</a> node.<b>cloneNode</b>(<i>deep</i>)<br>
