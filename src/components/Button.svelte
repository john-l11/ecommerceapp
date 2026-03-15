<script lang="ts">
  let { children, onclick = $bindable(), type, isFull } = $props();
</script>

<button
  class={[
    `text-white h-10 rounded-3xl m-3 relative block
    bg-blue-500 hover:bg-blue-300`,
    isFull ? "w-full p-0" : "px-3",
  ]}
  {onclick}
  {type}
>
  {@render children()}
</button>
