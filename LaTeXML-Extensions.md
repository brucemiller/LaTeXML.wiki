# LaTeXML Extensions, Plugins and other Tools
A variety of customization is possible using the options to `latexmlpost` or `latexmlc`).  The simplest option is adding your own CSS (using the `--cssfile=style.css` option to `latexmlpost` or `latexmlc`), or including Javascript (using the `--javascript=script.js` option), or even using custom XSLT to transform LaTeXML's internal format into the desired target (using the `--stylesheet=transform.xsl` option).  The extensions listed on this page provide more involved customizations that may be useful.

## LaTeXML Plugins
Although a properly modular Plugin architecture is still in the works (depending on a proper configuration system), some preliminary Plugins have been developed which provide some special-purpose post-processors. See [[LaTeXML Plugins|LaTeXML-Plugins]].

## Integrating LaTeXML into TeX editors
Many [TeX editors](https://en.wikipedia.org/wiki/Comparison_of_TeX_editors) have an integrated preview or export option. [This page](https://github.com/brucemiller/LaTeXML/wiki/Integrating-LaTeXML-into-TeX-editors) explains how to configure them in order to use LaTeXML as a TeX processing engine.