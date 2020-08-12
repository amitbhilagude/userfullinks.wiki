1. Prerequisites
   1. SSL except for localhost
   2. Sync worker
   3. Web app manifest
       1. Supports theme color
       2. Display mode: Standalone, Minimal UI or Full screen
       3. Icons
       4. Long Name and Short name: Used for display icon to downlaod(Home screen).Android takes care of upgrading this metadata for any new changes. iOS needs to download this icon again.
2. Overview
   1. Check into PWA builder site if site has complete perquisites of PWA 
   2. Recommended to use HTTP cache before using Sync worker cache
   3. Define different images for device size or network speed.
   4. Add preload attribute into link tag to support caching of manifest. it gets downloaded from cached if there is low network.
   5. Add metatag is it is absolutely necessary.
3. Html
   1. Theme-color metatag: Use this to support them color dynamically using javascript. e.g. Different theme color for routing pages
   2. apple-mobile-webapp-status-bar-style: Theme-color metatag is not supported by iOS use this tag for iOS device support.
  