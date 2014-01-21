Square lenses let you manage symmetric patterns in files, such as XML/SGML syntax, or quoting string (double vs simple).

Square lenses are built using the `square` operator with three parameters:

    square LEFT BODY RIGHT

where `LEFT` and `RIGHT` must assume the same language and match the same string.

As a simple example, let's pretend we need to match an XML-like string such as the following:

    <a>text</a>

where the opening and closing tags must match.

We could write a square lens such as:

    let xml = [ Util.del_str "<"                (* start of opening tag                          *)
              . square (key Rx.word)            (* LEFT side of square lens matches tag name     *)
                       (Util.del_str ">"        (* BODY:  end of opening tag                     *)
                        . store Rx.word         (*        get text value                         *)
                        . Util.del_str "</")    (*        start of closing tag                   *)
                       (del Rx.word "DEFAULT")  (* RIGHT side of square lens matches closing tag *)
              . Util.del_str ">" . Util.eol ]   (* end closing tag and add newline               *)
