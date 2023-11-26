A frontend using the Eclipse SWT framework should be the strategic goal for *scream*.

Reasons are many features that the classes from Eclipse deliver already, like:
* Brace balancing.
* Keyword expansion.
* Ready made forms for expressions like `let` et al.
* Text editors.

Complexity threshold is high, information seems good on a first glance, but is outdated and has dead ends.

# Strategy

Levelled approach.

## Level 1 -- Hello scream

* Based on swt, create a simple stand-alone application that offers only a single window that represents a (REPL-) console.  That is, it is possinle to enter Scheme-expressions that are executed and whose results are printed in the console.  The coupling beteen the console and the scream kernel is based on the interface offered by 




* [swt example](https://git.eclipse.org/r/plugins/gitiles/platform/eclipse.platform.swt/+/6c0e3d76ce668620fd159ac504e2b5d9a48852be)
  * http://www.java2s.com/Code/Java/SWT-JFace-Eclipse/SWTTextEditorDemo.htm
  * git clone ssh://git.eclipse.org:29418/platform/eclipse.platform.swt

* https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fsamples%2Forg.eclipse.swt.examples%2Fdoc-html%2Fswt_manual_setup.html
