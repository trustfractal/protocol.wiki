# What the data host library is and what can it do

## Support

Reach out to us by opening a issue here on GitHub or, if you are unable or unwilling to talk about your issue in public, send us an email to fractal-protocol-engineering@fractal.id

## Getting started

Install with

```
npm install TBA
```

Add these permissions to your manifest file:

```
  "content_security_policy": "script-src 'self' 'wasm-eval' 'unsafe-eval'; object-src 'self'",
  "permissions":[
     "tabs",
     "storage",
     "unlimitedStorage"
  ],
```

***NOTE***: We currently only support Manifest v.2. If you are using Manifest v.3, reach out to us to discuss our work-in-progress v.3 version.

In your *popup.html*, add the root element for our UI and include our script:

```
<head>
     ...
     <script defer src="data-host-build/popup.bundle.js"></script>
</head>
<body>
     ...
      <div id="fractal-data-host-container"></div>
</body>
```

Load your extension and our wallet should be right there! You probably want to hide our UI in a tab somewhere in your extension which would be very different depending on what you are building your app with (React, Angular, something else, etc.) so consult the docs of your app if you need further help.

## Reference implementation

A *minimal reference implementation* can be found in [the very same repo](https://github.com/trustfractal/protocol/tree/master/data-host/reference-implementation) you are looking at. Feel free to copy as much or as little off of it to get your work started and don't hesitate to contact us for any questions you might have.