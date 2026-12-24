# How it works

The extension has a background script, which is a service worker. Chrome adds a content
script to the web pages that you visit, but not to the frames inside a page.
`private/vite/manifest.ts` lists the pages that get no content script. The third script is
part of the Backoffice and is called "popup" or "popup script" here.

## Flow

The extension works by sending messages between the three scripts. The background can
communicate with both the content and the popup, but the content and popup can't
communicate with each other. Each message between them passes through the background
script. `src/helpers/ActionNames.ts` holds the names of the messages, and
`src/types/messages.types.ts` holds their fields.

There can be any number of content scripts, but there is one background and at most one
popup.

```mermaid
flowchart TD
    popup["popup"]
    background[["background"]]
    content1(["content A"])
    content2(["content B"])
    content3(["content C"])
    popup --> background
    background --> popup
    background --> content1
    background --> content2
    background --> content3
    content1 --> background
    content2 --> background
    content3 --> background
```

## Popup

When you press the button of the extension, the background script loads the Backoffice in
a popup window. The environment and the platform set the URL:
`private/vite/platformConfig.ts` lists them, and `src/constants.ts` holds the path. A
testing or development build has an options page on which you can set another URL. The URL
must match `externally_connectable` in the same config.

## Debugging

To debug the extension, go to `chrome://extensions` in Chrome and click the
`service worker` link for this extension. This opens a console window for the background
script. The content script logs to the console of the web page. Testing and development
builds log the messages between the scripts. The `Logger` does not log in a production
build.

## Flows

These are some of the flows of the extension.

### User opens popup

When the user clicks the extension button, the background script opens a popup with the
backoffice. When the popup connects, the background script sends it a message with the
version of the extension and the URL of the active tab. The popup script then sends a
message back to the background script to confirm that it is connected.

```mermaid
sequenceDiagram
    autonumber

    box rgb(180, 67, 0) Backoffice
    participant popup
    end

    box rgb(55, 182, 12) Extension
    participant background
    end

    box rgb(11, 140, 180) Active web page
    participant content
    end

    background ->> popup: booted <br> (version, url)
    popup ->> background: popupConnected

    background ->> popup: contentConnected <br> (settings)
```

> When the popup receives the `contentConnected` message, it starts
> [the flow to get the content of the web page](#get-content-of-active-web-page).

### Get content of active web page

This flow starts after the popup receives the `contentConnected` message, on the page for a
new shipment and on the page where the user links the fields. The popup can send a preset: a
ready-made set of linked fields for a platform. The background script looks up the linked
fields for the host name of the page, and adds them to the preset. When there is no preset
and no linked field, it sends nothing to the content script.

```mermaid
sequenceDiagram
    autonumber

    box rgb(180, 67, 0) Backoffice
    participant popup
    end

    box rgb(55, 182, 12) Extension
    participant background
    end

    box rgb(11, 140, 180) Active web page
    participant content
    end

    popup ->> background: getContent <br> (preset)
    background ->> content: getContent <br> (selectors)
    content ->> background: foundContent <br> (values)
    background ->> popup: foundContent <br> (values)
```

The backoffice uses these values to fill in the shipment screen.

### User saves settings in popup

```mermaid
sequenceDiagram
    autonumber

    box rgb(180, 67, 0) Backoffice
    participant popup
    end

    box rgb(55, 182, 12) Extension
    participant background
    end

    popup ->> background: saveSettings <br> (settings)
    background ->> popup: savedSettings
```

### Web pages load

Many web pages can be open at the same time. The background script keeps the connection of
each content script by the tab ID of its page. Content scripts don't know about each other.
The popup gets `contentConnected` only for the active tab.

```mermaid
sequenceDiagram
    autonumber

    box rgb(180, 67, 0) Backoffice
    participant popup
    end

    box rgb(55, 182, 12) Extension
    participant background
    end

    box rgb(11, 140, 180) Web page A
    participant contentA
    end

    box rgb(11, 140, 180) Web page B
    participant contentB
    end

    note over contentA: Web page A loads
    contentA ->> background: contentConnected
    background ->> contentA: contentConnected (id)
    background ->> popup: contentConnected (url), if active

    note over contentB: Web page B loads
    contentB ->> background: contentConnected
    background ->> contentB: contentConnected (id)
    background ->> popup: contentConnected (url), if active
```

> When the popup receives the `contentConnected` message, it starts
> [the flow to get the content of the web page](#get-content-of-active-web-page).
