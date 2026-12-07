---
title: "DeepWiki Q&A: alexbruf/google-goto-url-fix"
---
# DeepWiki Q&amp;A with Code Context for Repository: alexbruf/google-goto-url-fix

## Q1

運作原理?

### Answer

User asks "運作原理?" (how does it work?) about repo alexbruf/google-goto-url-fix. Search [codebase.Read](http://codebase.Read) background.js and content.js to explain how it works.Answer in Traditional Chinese, concise, with citations.這是一個 Manifest V3 瀏覽器擴充功能，用來把 Google 搜尋結果中的 `/goto` 重導向連結替換成可直接複製的真實目標網址。運作分為兩個部分：

## Content Script（`content.js`）— 掃描與改寫 DOM

- 注入到 Google 搜尋結果頁，掃描所有 `a[href]`，找出 hostname 為 `google.com`/`www.google.com` 且路徑為 `/goto` 或 `/goto/...` 的連結 google-goto-url-fix:11-19 

- 用 `MutationObserver` 監聽 DOM 變化（含 `href` 屬性變更），處理 Google 動態載入的結果 google-goto-url-fix:69-82 

- 找到的連結會排入佇列，以最多 3 個並發請求送 `resolve-goto` 訊息給 background；解析成功後把 `anchor.href` 改成真實網址，並用 `cache` 避免重複解析相同 URL google-goto-url-fix:42-63 

- 關閉時會把 `originals` Map 中記錄的原始 href 還原回去 google-goto-url-fix:86-96 

## Background Service Worker（`background.js`）— 解析重導向

- 收到 `resolve-goto` 訊息後，對該 `/goto` URL 發出 `fetch(..., { redirect: "manual", credentials: "include" })` google-goto-url-fix:108-113 

- 因為 Chrome 會把 manual 3xx 回應藏成 `opaqueredirect`，所以改用 `webRequest.onBeforeRedirect` 取得 `redirectUrl`；Firefox 不觸發觸發該事件，則透過 `onHeadersReceived` 讀取 `Location` 標頭 google-goto-url-fix:66-85 

- `pendingRedirects` Map 把 webRequest 事件回傳的目標網址對應回等待中的 Promise，並有 10 秒逾時保護 google-goto-url-fix:90-107 

## 開關控制

- 點擊工具列圖示切換 `enabled`（存於 `storage.local`），badge 顯示 "ON"，並傳 `set-enabled` 訊息給當前分頁的 content script 啟動或停止 google-goto-url-fix:31-43 

\`\`\`mermaid

sequenceDiagram

    participant CS as "content.js"

    participant BG as "background.js"

    participant G as "[google.com/goto](http://google.com/goto)"

    CS-&gt;&gt;CS: "掃描 / MutationObserver 找到 /goto 連結"

    CS-&gt;&gt;BG: "sendMessage: resolve-goto"

    BG-&gt;&gt;G: "fetch (redirect: manual)"

    G--&gt;&gt;BG: "3xx → webRequest 取得 Location"

    BG--&gt;&gt;CS: "{ ok: true, url }"

    CS-&gt;&gt;CS: "anchor.href = 真實網址"

\`\`\`

### Citations

**File:** content.js (L11-19)

\`\`\`javascript

  function isGotoLink(anchor) {

    try {

      const url = new URL(anchor.href);

      return (url.hostname === "[google.com](http://google.com)" || url.hostname === "[www.google.com](http://www.google.com)") &amp;&amp;

        (url.pathname === "/goto" || url.pathname.startsWith("/goto/"));

    } catch {

      return false;

    }

  }

\`\`\`

**File:** content.js (L42-63)

\`\`\`javascript

  function drain() {

    while (enabled &amp;&amp; active &lt; 3 &amp;&amp; queue.length) {

      const item = queue.shift();

      active += 1;

      api.runtime.sendMessage({ type: "resolve-goto", url: item.original })

        .then((result) =&gt; {

          if (!result?.ok || !result.url) return;

          cache.set(item.original, result.url);

          for (const \[anchor, original\] of originals) {

            if (enabled &amp;&amp; original === item.original &amp;&amp; anchor.isConnected) {

              anchor.href = result.url;

            }

          }

        })

        .catch(() =&gt; {})

        .finally(() =&gt; {

          queued.delete(item.original);

          active -= 1;

          drain();

        });

    }

  }

\`\`\`

**File:** content.js (L69-82)

\`\`\`javascript

    observer = new MutationObserver((mutations) =&gt; {

      for (const mutation of mutations) {

        mutation.addedNodes.forEach((node) =&gt; {

          if (node.nodeType === Node.ELEMENT\_NODE) scan(node);

        });

        if (mutation.type === "attributes") enqueue([mutation.target](http://mutation.target));

      }

    });

    observer.observe(document.documentElement, {

      childList: true,

      subtree: true,

      attributes: true,

      attributeFilter: \["href"\]

    });

\`\`\`

**File:** content.js (L86-96)

\`\`\`javascript

  function stop() {

    enabled = false;

    observer?.disconnect();

    observer = undefined;

    queue.length = 0;

    queued.clear();

    for (const \[anchor, original\] of originals) {

      if (anchor.isConnected) anchor.href = original;

    }

    originals.clear();

  }

\`\`\`

**File:** background.js (L31-43)

\`\`\`javascript

api.action.onClicked.addListener(async (tab) =&gt; {

  const enabled = !(await isEnabled());

  await [api.storage](http://api.storage).local.set({ \[ENABLED\_KEY\]: enabled });

  await updateAction(enabled);

  if ([tab.id](http://tab.id)) {

    try {

      await api.tabs.sendMessage([tab.id](http://tab.id), { type: "set-enabled", enabled });

    } catch {

      // The active tab is not a supported Google results page.

    }

  }

});

\`\`\`

**File:** background.js (L66-85)

\`\`\`javascript

api.webRequest.onBeforeRedirect.addListener(

  ({ url, redirectUrl }) =&gt; {

    finishPendingRedirect(url, redirectUrl);

  },

  gotoRequestFilter

);

// Firefox does not emit onBeforeRedirect for a fetch using redirect: "manual".

// Read Location while the response headers are available instead. This also

// catches Google's occasional non-3xx response carrying a Location header.

api.webRequest.onHeadersReceived.addListener(

  ({ url, responseHeaders = \[\] }) =&gt; {

    const location = responseHeaders.find(

      ({ name }) =&gt; name.toLowerCase() === "location"

    )?.value;

    if (location) finishPendingRedirect(url, location);

  },

  gotoRequestFilter,

  \["responseHeaders"\]

);

\`\`\`

**File:** background.js (L90-107)

\`\`\`javascript

  return new Promise((resolve, reject) =&gt; {

    let settled = false;

    const finish = (value, error) =&gt; {

      if (settled) return;

      settled = true;

      clearTimeout(timeout);

      pendingRedirects.delete(url);

      error ? reject(error) : resolve(value);

    };

    const timeout = setTimeout(() =&gt; {

      finish(undefined, new Error("Timed out waiting for Google's redirect"));

    }, 10000);

    // Chrome deliberately hides a manual 3xx response from fetch as an opaque

    // redirect, so webRequest supplies its destination. Firefox exposes the

    // Location header through onHeadersReceived instead of onBeforeRedirect.

    // The fetch fallback handles readable non-3xx responses such as HTTP 402.

    pendingRedirects.set(url, (redirectUrl) =&gt; finish(redirectUrl));

\`\`\`

**File:** background.js (L108-113)

\`\`\`javascript

    fetch(url, {

      method: "GET",

      credentials: "include",

      redirect: "manual",

      cache: "no-store"

    }).then((response) =&gt; {

\`\`\`

## Q2

"找到的連結會排入佇列，以最多 3 個並發請求送 resolve-goto 訊息給 background" 若超做3個連結呢?

### Answer

Explain queue behavior: links beyond 3 stay in queue until active &lt; 3. Read content.js enqueue part.Explain: extra links wait in `queue` array; drain() only processes while active &lt; 3; when a request finishes, finally decrements active and calls drain() again to pick up next. Also dedup via `queued` Set and `cache`.超過 3 個的連結不會遺失，而是留在 `queue` 陣列中等待。

流程如下：

- `enqueue()` 把每個符合條件的連結 `{ anchor, original }` 推入 `queue`，然後呼叫 `drain()` google-goto-url-fix:31-34 

- `drain()` 的 `while` 迴圈條件是 `active < 3 && queue.length`，所以同一時間最多只會發出 3 個 `resolve-goto` 請求；第 4 個之後的項目就停在佇列裡 google-goto-url-fix:42-46 

- 每個請求完成後（無論成功或失敗），`finally` 區塊會把 `active` 減 1 並再次呼叫 `drain()`，取出佇列中的下一個項目繼續處理 google-goto-url-fix:57-61 

另外有兩個減少排隊量的機制：

- `queued` Set 會去重：相同 URL 已在佇列或處理中時直接跳過，不重複入列 google-goto-url-fix:31-33 

- `cache` Map 記錄已解析的結果，之後遇到相同 URL 直接改寫 `href`，完全不進佇列 google-goto-url-fix:26-30 

所以效果等同於一個並發上限為 3 的工作佇列：連結會依序全部被解析，只是分批進行，避免一次對 Google 發出大量請求。

### Citations

**File:** content.js (L26-30)

\`\`\`javascript

    const cached = cache.get(original);

    if (cached) {

      anchor.href = cached;

      return;

    }

\`\`\`

**File:** content.js (L31-34)

\`\`\`javascript

    if (queued.has(original)) return;

    queued.add(original);

    queue.push({ anchor, original });

    drain();

\`\`\`

**File:** content.js (L42-46)

\`\`\`javascript

  function drain() {

    while (enabled &amp;&amp; active &lt; 3 &amp;&amp; queue.length) {

      const item = queue.shift();

      active += 1;

      api.runtime.sendMessage({ type: "resolve-goto", url: item.original })

\`\`\`

**File:** content.js (L57-61)

\`\`\`javascript

        .finally(() =&gt; {

          queued.delete(item.original);

          active -= 1;

          drain();

        });

\`\`\`

## Q3

"超過 3 個的連結不會遺失，而是留在 queue 陣列中等待" 等多久?

### Answer

Question: how long do queued links wait? Answer: no fixed wait time — they wait until a slot frees; each request has 10s timeout in background. So worst case roughly depends on number queued / 3 × up to 10s each. No explicit delay.沒有固定的等待時間——佇列中的連結不是用計時器輪詢，而是事件驅動：只要任何一個進行中的請求完成，`finally` 區塊就會立刻呼叫 `drain()` 取出下一個 google-goto-url-fix:57-61 。

所以實際等待時間取決於：

- **前面有幾個連結在排**：每完成一個請求就釋出一個名額，佇列以 FIFO 順序（`queue.shift()`）依序消化 google-goto-url-fix:42-46 

- **每個請求花多久**：正常情況是 Google 回應 3xx 重導向的時間；最壞情況是 background 端設的 **10 秒逾時**，逾時後 Promise reject，名額一樣會釋出 google-goto-url-fix:90-107 

換句話說，佇列中第 N 個連結最多等 `ceil(N/3)` 批次的請求時間；即使全部卡住，每批最多卡 10 秒就會繼續前進，不會永久卡住。唯一的例外是使用者關閉功能時 `stop()` 會直接清空 `queue`，未處理的連結就放棄解析（href 維持原樣） google-goto-url-fix:86-96 。

### Citations

**File:** content.js (L42-46)

\`\`\`javascript

  function drain() {

    while (enabled &amp;&amp; active &lt; 3 &amp;&amp; queue.length) {

      const item = queue.shift();

      active += 1;

      api.runtime.sendMessage({ type: "resolve-goto", url: item.original })

\`\`\`

**File:** content.js (L57-61)

\`\`\`javascript

        .finally(() =&gt; {

          queued.delete(item.original);

          active -= 1;

          drain();

        });

\`\`\`

**File:** content.js (L86-96)

\`\`\`javascript

  function stop() {

    enabled = false;

    observer?.disconnect();

    observer = undefined;

    queue.length = 0;

    queued.clear();

    for (const \[anchor, original\] of originals) {

      if (anchor.isConnected) anchor.href = original;

    }

    originals.clear();

  }

\`\`\`

**File:** background.js (L90-107)

\`\`\`javascript

  return new Promise((resolve, reject) =&gt; {

    let settled = false;

    const finish = (value, error) =&gt; {

      if (settled) return;

      settled = true;

      clearTimeout(timeout);

      pendingRedirects.delete(url);

      error ? reject(error) : resolve(value);

    };

    const timeout = setTimeout(() =&gt; {

      finish(undefined, new Error("Timed out waiting for Google's redirect"));

    }, 10000);

    // Chrome deliberately hides a manual 3xx response from fetch as an opaque

    // redirect, so webRequest supplies its destination. Firefox exposes the

    // Location header through onHeadersReceived instead of onBeforeRedirect.

    // The fetch fallback handles readable non-3xx responses such as HTTP 402.

    pendingRedirects.set(url, (redirectUrl) =&gt; finish(redirectUrl));

\`\`\`