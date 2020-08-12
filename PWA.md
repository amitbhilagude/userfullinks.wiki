1. Prerequisites
   1. SSL except for localhost
   2. Sync worker
   3. Web app manifest
       1. Supports theme color
       2. Display mode: Standalone, Minimal UI or Full screen
       3. Icons
       4. Long Name and Short name: Used for display icon to downlaod(Home screen). 
2. Overview
   1. Check into PWA builder site if site has complete perquisites of PWA 
   2. Recommended to use HTTP cache before using Sync worker cache
   3. Define different images for device size or network speed.
   4. Add preload attribute into link tag to support caching of manifest. it gets downloaded from cached if there is low network.
  