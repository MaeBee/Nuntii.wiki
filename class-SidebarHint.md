Pops a hint box with the given text in the sidebar. Text can be set in two ways:

    $mySidebarHint = new SidebarHint("Hello World");

or

    $mySidebarHint = new SidebarHint();
    $mySidebarHint->SetText("Hello World");

An ID can be set with

    $mySidebarHint->SetID("mysidebarhint");