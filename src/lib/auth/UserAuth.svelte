<script lang="ts">
  import HeaderText from "../../components/HeaderText.svelte";
  import InputField from "../../components/InputField.svelte";
  import PasswordField from "../../components/PasswordField.svelte";
  import Button from "../../components/Button.svelte";


</script>

<div class="h-screen w-screen grid grid-cols-2">
<!-- TODO: Add all the buttons that will use the oauth created in the backend -->
  <div class="w-full h-full"></div>
  <div
    class="w-auto h-full text-center p-5 flex flex-col
        justify-center
        border-l border-[rgb(15,15,15)]
      bg-[rgb(43,56,73)]"
  >
    <form class="flex flex-col flex-wrap p-3">
      <HeaderText>User Login</HeaderText>
      <InputField id="uname" label="Username" />
      <PasswordField id="passwd" label="Password" />
      <Button isFull={true} type="submit">Submit</Button>
    </form>
  </div>
</div>
