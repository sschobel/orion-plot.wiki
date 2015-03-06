# Notes
## Notes Applicable to Development
### Create custom entities for an SVG document

This example includes !DOCTYPE tags which specify an attribute added to a view entity
as well as a new entity

    <?xml version="1.0" standalone="no"?>
    <!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" 
      "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd" [

    <!ENTITY % SVG.view.extra.content  "| customNS:customElement" >
    <!ATTLIST %SVG.view.qname;
      xmlns:customNS CDATA #FIXED "http://www.example.org/customNS"
      customNS:customAttr CDATA #IMPLIED>
    <!ELEMENT customNS:customElement EMPTY>
    <!ATTLIST customNS:customElement
      xmlns:customNS CDATA #FIXED "http://www.example.org/customNS"
      info CDATA #IMPLIED>
    ]>
    <svg xmlns="http://www.w3.org/2000/svg" version="1.1"
     width="8cm" height="4cm">
      <desc>Extend the 'view' element via the internal DTD subset</desc>
      <!-- Presumably, some great graphics would go here. -->
      <view viewBox="100 110 20 30" customNS:customAttr="123">
        <customNS:customElement info="abc"/>
      </view>
    </svg>