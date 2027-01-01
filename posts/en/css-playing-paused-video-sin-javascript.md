# CSS Now Knows When a Video Is Playing: :playing and :paused without JavaScript

Highlighting the card of the video being played looked easy, but it required JavaScript: listening to events, adding a class and removing it later. Now you can do it with CSS alone.

The state selectors for audio and video [now work in the main browsers](https://web.dev/blog/web-platform-11-2026). They arrived in Chrome and Edge with version 158, in Firefox with 150 and had been in Safari since 15.4.

## Which selectors exist

- `:playing` when it is being played.
- `:paused` when it is paused or has not started yet.
- `:buffering` when it stops because it lacks data.
- `:stalled` when it waits for data and none arrives.
- `:seeking` when the person jumps to another moment.
- `:muted` when it has no sound.
- `:volume-locked` when the system does not let the page change the volume.

## Advantages

- **Less code.** The events that only added and removed classes disappear.
- **Fewer bugs.** The style follows the real state of the video, not a class someone forgot to update.
- **It works for audio and video**, with the same rules.

## A simple example

Imagine a card with a video and a "No sound" notice:

<pre class="code-block"><code>&lt;div class="card"&gt;&#10;  &lt;video src="demo.mp4" controls muted&gt;&lt;/video&gt;&#10;  &lt;p class="notice"&gt;No sound&lt;/p&gt;&#10;&lt;/div&gt;</code></pre>

With `:has()` the card reacts to what happens inside:

<pre class="code-block"><code>.card { border: 3px solid gray; }&#10;.notice { display: none; }&#10;&#10;.card:has(video:playing) { border-color: green; }&#10;.card:has(video:muted) .notice { display: block; }</code></pre>

When it plays, the border turns green. When the sound is turned on, the notice disappears. If the video is paused, the border goes back to gray.

## A confusing detail

A video that stopped to load **still counts as** `:playing`, because the person did not pause it. That is how the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:playing) explains it.

If you want a different style while it loads, write the `:buffering` rule after the `:playing` one. Both apply at the same time and the last one wins.

## Where it can help you

- **Galleries and courses:** highlight the lesson being played.
- **Covers with a background video:** dim the text while it plays.
- **Audio players:** animate an icon only when there is music.

## When to stay with JavaScript

- **To act, not just to show.** Pausing other videos or saving progress is still a job for JavaScript.
- **If your audience uses old browsers.** Full support dates from November 2026.
- **For embedded players**, such as those from other sites inside an `iframe`. Your CSS cannot see what happens there.

## Tips

- **Don't combine these selectors with others in the same rule.** If a browser does not know one of them, it ignores the whole rule.
- **Treat it as an enhancement.** The page should make sense even if the border never changes.
- **Don't rely on color alone** to show the state. Add a text or an icon.

## Conclusion

It is a small change that removes repetitive code. Look in your project for a class like `is-playing`: if it is only there for styling, you can probably replace it with one line of CSS.
