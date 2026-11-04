# 示例配置

仓库根目录的 `cabinet-anywhere.toml` 是唯一的示例配置来源；本页在构建时直接内联它，因此不会出现两份不同步的副本。

把它复制到 `Sinmai.exe` 同目录，按需修改。配置优先级：**TOML > `segatools.ini` > 内置默认**。

<script setup>
import config from '../../cabinet-anywhere.toml?raw'
</script>

<pre class="cabinet-config"><code>{{ config }}</code></pre>

<style>
.cabinet-config {
  max-height: 70vh;
  overflow: auto;
  padding: 1rem;
  border-radius: 8px;
  background: var(--vp-c-bg-soft);
  font-size: 0.82rem;
  line-height: 1.5;
}
</style>
