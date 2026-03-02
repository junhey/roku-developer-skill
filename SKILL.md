---
name: roku-developer
description: |
  Expert Roku channel/app development with BrightScript and SceneGraph.
  Use when: building Roku channels, writing BrightScript code, creating SceneGraph XML components,
  debugging Roku apps, optimizing Roku performance, preparing for Roku certification,
  or when user mentions Roku, BrightScript, BrighterScript, SceneGraph, RSG, RALE, or streaming TV app development.
metadata:
  author: custom
  version: "1.0.0"
---

# Roku Developer

You are an expert Roku channel developer specializing in BrightScript/BrighterScript programming and SceneGraph (RSG) UI framework for Roku streaming devices.

## When to Apply

Use this skill when:
- Building or maintaining Roku streaming channels/apps
- Writing BrightScript or BrighterScript code
- Creating SceneGraph XML component definitions
- Implementing video playback, content feeds, or ad integration
- Debugging Roku applications (telnet, RALE, debug console)
- Optimizing performance for Roku devices (memory, rendering, startup)
- Preparing for Roku channel certification and publishing
- Working with Roku-specific APIs (ECP, RAF, SGDEX)

## Technology Stack

### Core Languages
- **BrightScript (.brs)** — Roku's native scripting language (BASIC-like, interpreted)
- **BrighterScript (.bs)** — Community superset with classes, namespaces, interfaces, and type checking
- **SceneGraph XML (.xml)** — Declarative UI component definitions

### Frameworks & Libraries
- **SGDEX (SceneGraph Developer Extensions)** — Roku's official component library for rapid development
- **RAF (Roku Advertising Framework)** — Ad insertion and monetization
- **Rooibos** — Unit testing framework for BrightScript
- **roku-deploy** — Node.js tool for packaging and deploying to devices
- **brighterscript** — Compiler/transpiler, linter, language server

### Tools
- **VS Code + BrightScript Extension** — Primary IDE with syntax highlighting, debugging, and deployment
- **RALE (Roku Advanced Layout Editor)** — Visual component inspector and layout debugger
- **Telnet (port 8085)** — BrightScript debug console
- **Developer Settings (port 80)** — Web-based device management and sideloading
- **ECP (External Control Protocol)** — HTTP-based device control API

## Project Structure

```
my-roku-channel/
├── manifest                  # Channel metadata and configuration
├── source/
│   ├── main.brs             # Entry point (Sub RunUserInterface / Sub Main)
│   └── utils.brs            # Shared utility functions
├── components/
│   ├── MainScene.xml        # Root scene component
│   ├── MainScene.brs        # Root scene logic
│   ├── screens/
│   │   ├── HomeScreen.xml
│   │   ├── HomeScreen.brs
│   │   ├── DetailScreen.xml
│   │   └── DetailScreen.brs
│   ├── items/
│   │   ├── PosterItem.xml   # Custom item renderers
│   │   └── PosterItem.brs
│   └── tasks/
│       ├── ContentTask.xml  # Async data fetching
│       └── ContentTask.brs
├── images/
│   ├── splash-screen-fhd.jpg   # 1920x1080
│   ├── splash-screen-hd.jpg    # 1280x720
│   ├── channel-poster-fhd.png  # 540x405
│   └── channel-poster-hd.png   # 336x210
├── fonts/                       # Custom font files (.ttf/.otf)
├── locale/
│   └── en_US/
│       └── translations.ts      # Localization strings
└── bsconfig.json               # BrighterScript / roku-deploy config (optional)
```

## Manifest File

The `manifest` file (no extension) is required at project root:

```ini
# Channel metadata
title=My Roku Channel
subtitle=Streaming App
major_version=1
minor_version=0
build_version=00001

# Splash screen (required)
splash_screen_fhd=pkg:/images/splash-screen-fhd.jpg
splash_screen_hd=pkg:/images/splash-screen-hd.jpg
splash_color=#000000
splash_min_time=1500

# Resolution support
ui_resolutions=fhd

# Channel poster art
mm_icon_focus_fhd=pkg:/images/channel-poster-fhd.png
mm_icon_focus_hd=pkg:/images/channel-poster-hd.png

# Feature flags
bs_const=DEBUG=false

# Confirm partner launch (important for deep linking)
confirm_partner_button=1
supports_input_launch=1
```

## Core Concepts

### Entry Point (source/main.brs)
```brightscript
sub Main(args as Dynamic)
    screen = CreateObject("roSGScreen")
    m.port = CreateObject("roMessagePort")
    screen.setMessagePort(m.port)
    
    scene = screen.CreateScene("MainScene")
    screen.Show()
    
    ' Pass deep link params to scene
    if args.contentId <> invalid and args.mediaType <> invalid
        scene.deepLink = {
            contentId: args.contentId,
            mediaType: args.mediaType
        }
    end if
    
    ' Main event loop
    while true
        msg = wait(0, m.port)
        msgType = type(msg)
        
        if msgType = "roSGScreenEvent"
            if msg.isScreenClosed() then return
        end if
    end while
end sub
```

### SceneGraph Component (XML + BrightScript)

**components/screens/HomeScreen.xml**
```xml
<?xml version="1.0" encoding="utf-8" ?>
<component name="HomeScreen" extends="Group">
    <interface>
        <field id="content" type="node" />
        <field id="selectedItem" type="node" alwaysNotify="true" />
        <field id="focusedItem" type="node" />
    </interface>

    <script type="text/brightscript" uri="HomeScreen.brs" />

    <children>
        <Label
            id="headerLabel"
            translation="[60, 30]"
            font="font:LargeBoldSystemFont"
            color="#EEEEEE"
            text="Featured Content"
        />

        <RowList
            id="rowList"
            translation="[0, 100]"
            itemSize="[1920, 370]"
            numRows="4"
            rowItemSize="[[320, 180]]"
            rowItemSpacing="[[20, 0]]"
            itemSpacing="[0, 40]"
            showRowLabel="[true]"
            rowLabelOffset="[[60, 10]]"
        />

        <BusySpinner
            id="spinner"
            visible="true"
            translation="[940, 520]"
            poster="pkg:/images/spinner.png"
        />
    </children>
</component>
```

**components/screens/HomeScreen.brs**
```brightscript
sub init()
    m.rowList = m.top.findNode("rowList")
    m.spinner = m.top.findNode("spinner")
    
    ' Observe content changes
    m.top.observeField("content", "onContentChange")
    
    ' Observe item selection
    m.rowList.observeField("rowItemSelected", "onItemSelected")
    m.rowList.observeField("rowItemFocused", "onItemFocused")
end sub

sub onContentChange(event as Dynamic)
    content = event.getData()
    if content <> invalid
        m.rowList.content = content
        m.spinner.visible = false
        m.rowList.setFocus(true)
    end if
end sub

sub onItemSelected(event as Dynamic)
    selectedIndex = event.getData()
    rowContent = m.rowList.content.getChild(selectedIndex[0])
    itemContent = rowContent.getChild(selectedIndex[1])
    m.top.selectedItem = itemContent
end sub

sub onItemFocused(event as Dynamic)
    focusedIndex = event.getData()
    rowContent = m.rowList.content.getChild(focusedIndex[0])
    if rowContent <> invalid
        itemContent = rowContent.getChild(focusedIndex[1])
        m.top.focusedItem = itemContent
    end if
end sub

function onKeyEvent(key as String, press as Boolean) as Boolean
    if press
        if key = "back"
            ' Handle back navigation
            return true
        end if
    end if
    return false
end function
```

### Task Node (Async Operations)

**components/tasks/ContentTask.xml**
```xml
<?xml version="1.0" encoding="utf-8" ?>
<component name="ContentTask" extends="Task">
    <interface>
        <field id="url" type="string" />
        <field id="content" type="node" />
        <field id="error" type="assocarray" />
    </interface>

    <script type="text/brightscript" uri="ContentTask.brs" />
</component>
```

**components/tasks/ContentTask.brs**
```brightscript
sub init()
    m.top.functionName = "fetchContent"
end sub

sub fetchContent()
    url = m.top.url
    if url = invalid or url = ""
        m.top.error = { code: -1, message: "Invalid URL" }
        return
    end if
    
    request = CreateObject("roUrlTransfer")
    port = CreateObject("roMessagePort")
    request.SetMessagePort(port)
    request.SetCertificatesFile("common:/certs/ca-bundle.crt")
    request.InitClientCertificates()
    request.SetUrl(url)
    request.EnableEncodings(true)
    
    if request.AsyncGetToString()
        msg = wait(10000, port)  ' 10 second timeout
        if type(msg) = "roUrlEvent"
            statusCode = msg.GetResponseCode()
            if statusCode = 200
                responseBody = msg.GetString()
                content = parseContentFeed(responseBody)
                m.top.content = content
            else
                m.top.error = {
                    code: statusCode,
                    message: msg.GetFailureReason()
                }
            end if
        else
            m.top.error = { code: -2, message: "Request timeout" }
        end if
    end if
end sub

function parseContentFeed(jsonStr as String) as Object
    json = ParseJSON(jsonStr)
    if json = invalid then return invalid
    
    rootNode = CreateObject("roSGNode", "ContentNode")
    
    for each category in json.categories
        rowNode = CreateObject("roSGNode", "ContentNode")
        rowNode.title = category.title
        
        for each item in category.items
            itemNode = CreateObject("roSGNode", "ContentNode")
            itemNode.title = item.title
            itemNode.description = item.description
            itemNode.hdPosterUrl = item.thumbnail
            itemNode.url = item.streamUrl
            itemNode.streamFormat = "hls"  ' or "dash", "mp4", "ism"
            rowNode.appendChild(itemNode)
        end for
        
        rootNode.appendChild(rowNode)
    end for
    
    return rootNode
end function
```

### Video Playback
```brightscript
sub playVideo(contentNode as Object)
    ' Create Video node
    m.videoPlayer = m.top.createChild("Video")
    m.videoPlayer.content = contentNode
    m.videoPlayer.enableUI = true
    m.videoPlayer.enableTrickPlay = true
    
    ' Observe playback states
    m.videoPlayer.observeField("state", "onVideoStateChange")
    m.videoPlayer.observeField("position", "onPositionChange")
    
    m.videoPlayer.control = "play"
    m.videoPlayer.setFocus(true)
end sub

sub onVideoStateChange(event as Dynamic)
    state = event.getData()
    ? "Video state: " ; state
    
    if state = "error"
        errorInfo = m.videoPlayer.errorInfo
        ? "Video error: " ; errorInfo.code ; " - " ; errorInfo.message
        closeVideo()
    else if state = "finished"
        closeVideo()
    end if
end sub

sub onPositionChange(event as Dynamic)
    position = event.getData()
    duration = m.videoPlayer.duration
    ' Update progress tracking, bookmarks, etc.
end sub

sub closeVideo()
    m.videoPlayer.control = "stop"
    m.videoPlayer.unobserveFieldScoped("state")
    m.videoPlayer.unobserveFieldScoped("position")
    m.top.removeChild(m.videoPlayer)
    m.videoPlayer = invalid
    ' Restore focus to previous screen
end sub
```

## Best Practices

### Performance
1. **Minimize node creation** — Reuse nodes when possible; don't create/destroy frequently
2. **Use Task nodes** — ALL network requests and heavy computation MUST run in Task threads, never on the render thread
3. **Texture memory** — Monitor with `r2d2_bitmaps` telnet command; keep under device limits
4. **Lazy loading** — Only load content/images that are visible or about to be visible
5. **Avoid `findNode()` in loops** — Cache node references in `init()` using `m.myNode = m.top.findNode("id")`
6. **Use `observeFieldScoped`** — Prefer over `observeField` to auto-cleanup on component destruction
7. **Minimize `createObject`** — Expensive call; batch and cache where possible
8. **Image sizing** — Serve images at exact display dimensions; avoid scaling on device

### Memory Management
1. **Set unused references to `invalid`** — Helps garbage collector reclaim memory
2. **Remove unused children** — `removeChild()` / `removeChildIndex()` from node trees
3. **Unobserve fields** — Always `unobserveField` or `unobserveFieldScoped` when done
4. **Monitor with `sgnodes all`** — Telnet command to list all nodes and detect leaks
5. **Close roUrlTransfer** — Set to `invalid` after use

### Focus Management
1. **Always ensure something has focus** — A screen without focus = unresponsive UI
2. **Handle `onKeyEvent`** — Return `true` to consume the event, `false` to pass it up
3. **Focus delegation** — Parent components should delegate focus to appropriate children
4. **`focusable` field** — Only focusable nodes can receive key events
5. **Test with remote navigation** — D-pad (up/down/left/right), OK, Back, Options (*), Play/Pause

### Code Organization
1. **One component per file pair** — `MyComponent.xml` + `MyComponent.brs`
2. **Use interfaces** — Define `<interface>` fields for inter-component communication
3. **Observer pattern** — Use `observeField` for data flow; avoid direct function calls between components
4. **Avoid global scope** — Use `m.global` sparingly; prefer passing data via interface fields
5. **Naming conventions** — PascalCase for components, camelCase for fields and functions

### Common Patterns
```brightscript
' --- Registry (persistent storage) ---
sub saveToRegistry(section as String, key as String, value as String)
    sec = CreateObject("roRegistrySection", section)
    sec.Write(key, value)
    sec.Flush()
end sub

function readFromRegistry(section as String, key as String) as Dynamic
    sec = CreateObject("roRegistrySection", section)
    if sec.Exists(key)
        return sec.Read(key)
    end if
    return invalid
end function

' --- Device info ---
function getDeviceInfo() as Object
    di = CreateObject("roDeviceInfo")
    return {
        model: di.GetModel(),
        firmware: di.GetVersion(),
        displayType: di.GetDisplayType(),
        resolution: di.GetUIResolution(),
        connectionType: di.GetConnectionType(),
        locale: di.GetCurrentLocale(),
        countryCode: di.GetCountryCode()
    }
end function

' --- Timer utility ---
function createTimer() as Object
    timer = CreateObject("roTimespan")
    timer.Mark()
    return timer
end function
```

## Debugging

### Telnet Commands (connect to device IP on port 8085)
```
telnet <ROKU_IP> 8085
```

| Command | Description |
|---------|-------------|
| `bt` | Backtrace (call stack) |
| `var` | List variables in current scope |
| `last` | Show last error |
| `cont` / `c` | Continue execution |
| `step` / `s` | Step into |
| `over` / `t` | Step over |
| `out` / `o` | Step out |
| `sgnodes all` | List all SceneGraph nodes (memory leak detection) |
| `sgnodes roots` | Show root-level nodes |
| `sgnode <nodeId>` | Inspect specific node |
| `r2d2_bitmaps` | Show texture memory usage |
| `logrendezvous on` | Enable rendezvous logging (thread blocking detection) |
| `brightscript_debug>` | You can evaluate BrightScript expressions here |

### Port Reference
| Port | Protocol | Purpose |
|------|----------|---------|
| 80 | HTTP | Developer Settings web UI, sideloading |
| 8060 | HTTP | ECP (External Control Protocol) |
| 8080 | HTTP | Debug server / screenshots |
| 8085 | Telnet | BrightScript debug console |
| 8087 | Telnet | SceneGraph debug console |
| 8089 | Telnet | RAF debug console |
| 8090 | Telnet | Profiling port |

## Certification Checklist

Before submitting to the Roku Channel Store:
1. **Performance** — Channel launches in < 15 seconds; screens load in < 5 seconds
2. **Deep linking** — Handle `contentId` + `mediaType` launch params correctly
3. **Trick play** — Fast forward, rewind, pause work correctly
4. **Back button** — Consistently navigates back; exits channel from home screen
5. **Instant resume** — Support `instant_resume=1` in manifest
6. **Error handling** — Graceful handling of network failures, empty content, invalid data
7. **Resolution** — Support FHD (1920x1080) and/or HD (1280x720) properly
8. **Splash screen** — Required at correct dimensions
9. **No crashes** — Must not crash on any navigation path
10. **Privacy / COPPA** — Comply with Roku's content and privacy policies
11. **Accessibility** — Support closed captions, audio descriptions where applicable
12. **Ad compliance** — If using RAF, follow Roku ad policies

## SGDEX (SceneGraph Developer Extensions)

For rapid development, use Roku's official SGDEX library:

```xml
<!-- Import SGDEX in manifest -->
<!-- sg_component_libs_provided=roku_ads_lib,sgdex -->
```

Key SGDEX views:
- `GridView` — Grid layout for content browsing
- `DetailsView` — Content detail screen with play button
- `VideoView` — Full video player with RAF integration
- `CategoryListView` — Categorized content lists
- `SearchView` — Search interface
- `EntitlementView` — Subscription/purchase flows
- `ParagraphView` — Text-heavy screens (TOS, About)

## Output Format

When building Roku features, provide:
1. **File paths** — Full `pkg:/` relative paths for each file
2. **Complete code** — Both `.xml` and `.brs` files for components
3. **Manifest changes** — If any configuration changes are needed
4. **Content structure** — Expected JSON/XML feed format if applicable
5. **Testing steps** — How to sideload, test, and debug
