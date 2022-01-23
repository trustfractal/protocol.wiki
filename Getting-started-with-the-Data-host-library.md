# What the data host library is and what can it do

## Support

Reach out to us by opening a issue here on github or, if you are unable or unwilling to talk about your issue in public, send us an email to fractal-protocol-engineering@fractal.id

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

In your *popup.html*, add somewhere the root element for our UI and include our script:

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


## Reference implementation