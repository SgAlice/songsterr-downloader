<script lang="ts">
  import { page } from '$app/state';
  import { buildBookmarkletHref } from '$lib/bookmarklet/bookmarklet';
  import { formState } from '$lib/runes/form-state.svelte';
  import { toast } from '@zerodevx/svelte-toast';
  import BookmarkletDragPreview from './BookmarkletDragPreview.svelte';

  const href = $derived(buildBookmarkletHref(`${page.url.origin}/`));

  // Expanded by default; re-opens if a blocked link lookup happens after
  // the user collapsed it.
  let open = $state(true);
  $effect(() => {
    if (formState.songsterrBlocked) open = true;
  });

  function preventRunningHere(event: MouseEvent): void {
    // Clicking it here would only run it on our own page.
    event.preventDefault();
    toast.push(
      '请把这个按钮拖到书签栏，然后在 Songsterr 曲谱页面上点击它。'
    );
  }
</script>

<details
  class="mt-6 rounded-lg border border-slate-300 dark:border-slate-600 p-4 text-sm"
  bind:open
>
  <summary class="cursor-pointer font-semibold">
    {#if formState.songsterrBlocked}
      Songsterr 目前屏蔽了链接下载，请改用下面的方法 👇
    {:else}
      无法下载？试试书签工具
    {/if}
  </summary>

  <ol
    class="list-decimal ml-5 mt-3 space-y-2 text-slate-700 dark:text-slate-300"
  >
    <li class="relative">
      把这个按钮拖到书签栏：<BookmarkletDragPreview />
      <div class="my-2">
        <a
          {href}
          onclick={preventRunningHere}
          draggable="true"
          class="inline-block px-3 py-1 font-semibold text-white bg-blue-500 border border-blue-600 rounded shadow cursor-grab"
          >⬇ Songsterr Downloader</a
        >
      </div>
      <span class="text-xs text-slate-500">
        看不到书签栏？按 Ctrl+Shift+B（Mac 上按 ⌘+Shift+B）。
      </span>
    </li>
    <li>在 songsterr.com 上打开任意一首歌的曲谱。</li>
    <li>
      点击这个书签，会自动打开本页面，曲谱已准备好下载。
    </li>
  </ol>

  <p class="mt-3 text-xs text-slate-500">
    书签会从你已打开的 Songsterr 页面读取曲谱，并在浏览器中直接生成下载文件。建议使用电脑浏览器。
  </p>
</details>
