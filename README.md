# YT Turbo

A Chrome extension that removes the delays YouTube's own interface adds on your computer. It does not touch the network, so videos do not download faster, but the page stops making you wait.

## What it fixes

YouTube animates almost everything, keeps a glow around the player that samples video frames on the GPU, snapshots parts of the page on every layout change and waits about 300 ms after a click to see whether it becomes a double click. I measured these delays on a live page and removed them one by one. Click to pause went from 305 ms to under 50 ms, and the first opening of the settings panel went from 97 ms to 15 ms because the extension builds it in advance. A real double click still opens fullscreen.

Every fix is a switch in the popup and applies immediately. The switches cut animations and hover effects, turn off ambient mode and view transitions, speed up fullscreen, start loading comments right away, skip rendering of offscreen blocks and turn off hover previews, blur and smooth scrolling.

Entering fullscreen itself is done by Chrome and Windows, and network time and video decoding are untouched, so those cannot get faster.

## Install

Open chrome://extensions, turn on Developer mode, click Load unpacked and select this folder. The switches are behind the extension icon on YouTube.
