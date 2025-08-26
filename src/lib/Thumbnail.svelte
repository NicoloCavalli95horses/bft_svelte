<script>
  let { item } = $props();

  // ===============
  // Functions
  // ===============
  function onclick() {
    alert(item.is_premium ? "premium content" : "free content");
  }
</script>

<button class="img-wrapper" {onclick}>
  <img src={item.src} alt="img" />
  {#if item.is_premium}
    <div class="badge">🔒</div>
  {/if}
</button>

<style>
  .img-wrapper {
    margin: 10px;
    position: relative;
    cursor: pointer;
  }

  .badge {
    position: absolute;
    bottom: 10px;
    right: 6px;
    border-radius: 4px;
    background-color: lightyellow;
    font-size: 20px;
  }
</style>
