    var unique_id = {                     // unique ID, used in checkbox and as filename in case of external script
      name: "Example",                    // display name, used in notification and in settings
      loadType: "document|json",          // optional, more info in `process`
      baseURL: "http://example.com",      // optional, used when `http` not present in other URLs
      loadURL: "/about",                  // URL to load notifications from, preferably the smallest subpage you can get
      loginURL: "/login",                 // optional, opened after clicking on notification displayed when `loggedIn` (see below) returns false
      method: "POST",                     // optional, defaults to GET and probably will never be used
      messages: ["msg1", "msg2"],         // messages to display, some pages have multiple types of notifications (for example Facebook), must be Array
      URLs: ["/PMs"],                     // optional, URLs to open when notification box is clicked, shares index with `messages`
      config: ["messages", "notes"],      // optional, messages displayed in config; when set, must be same length as `messages`
      // icon: "",                        // WIP, don't use
      process: function(xhr) {            // process loadded page
        console.log(xhr);                 // GM_xhr object, https://wiki.greasespot.net/GM_xmlhttpRequest#Response_Object
        if(this.loadType === "document")
          console.log(this.document);     // Document interface, you can `.querySelector` on it, etc.
        else if(this.loadType === "json")
          console.log(this.json);         // parsed JSON, Object
        this.notify(0);                   // displays notification, index used in `messages` and `URLs`
      },
      loggedIn: function(xhr) {           // optional, when returns false, `process` does not run and log-in notification is displayed
        return this.json.error === 0;
      }
    };

Minimal working example:

    var example = {
      name: "Example",
      loadURL: "http://example.com/messages",
      messages: ["New message."],
      process: function(xhr) {
        if(xhr.responseText.indexOf("unread message") > -1)
          this.notify(0);
      }
    };