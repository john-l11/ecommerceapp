<script lang="ts">
  let { label, id } = $props();
</script>

<div class="m-3 relative">
  <input
    type="password"
    {id}
    name={id}
    placeholder=" "
    class="block px-2.5 pb-2.5 pt-4 w-full
          text-sm text-heading
          duration-300
          bg-transparent rounded-3xl
          border border-gray-500 border-default-medium
          appearance-none focus:outline-none
          focus:ring-0 focus:border-brand peer
          hover:border-white"
  />
  <label
    for={id}
    class="absolute text-sm text-body
          duration-300
          transform -translate-y-1.5 translate-x-1 scale-75 top-2 z-10 origin-left
          bg-neutral-primary px-2 peer-focus:px-2 peer-focus:text-fg-brand
          peer-placeholder-shown:scale-100 peer-placeholder-shown:-translate-y-1/2
          peer-placeholder-shown:top-1/2 peer-focus:top-2 peer-focus:scale-75
          peer-focus:-translate-y-1.5 peer-focus:translate-x-1 rtl:peer-focus:translate-x-1/4
          rtl:peer-focus:left-auto inset-s-1 peer-focus:text-white"
  >
    {label}
  </label>
</div>
