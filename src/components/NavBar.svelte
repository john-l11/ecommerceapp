<script lang="ts">
  const menus = [
    { label: "home", path: "/" },
    { label: "login", path: "/login" },
    { label: "browse", path: "/shop" }
  ];
</script>

<div
  class="h-13 w-screen top-0
      fixed z-50
      text-xl p-0.5 flex
      bg-linear-90 from-gray-600 via-gray-700 to-gray-800"
>
  {#each menus as menu}
    <div class="mx-2 my-1">
      <a
        href={menu.path}
        class="group relative text-white-600 transition duration-300"
      >
        <button
          class={`font-bold p-1 m-0.5 rounded-md 
              cursor-pointer
              drop-shadow-gray-800 drop-shadow-md`}
        >
          {menu.label}
          <span
            class={`absolute bottom-0 left-0 h-0.5 w-full
                bg-blue-500
                origin-bottom-left 
                transform scale-x-0 
                transition-transform duration-300 ease-out 
                group-hover:scale-x-100`}
          ></span>
        </button>
      </a>
    </div>
  {/each}
</div>
