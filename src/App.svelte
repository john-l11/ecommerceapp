<script>
  import { Router } from "@mateothegreat/svelte5-router";
  import NavBar from "./components/NavBar.svelte";
  import Home from "./routes/Home.svelte";
  import Login from "./routes/Login.svelte";
  import NotFound from "./routes/NotFound.svelte";
  import Shop from "./routes/Shop.svelte";

  const routes = [
    { path: "/", component: Home },
    { path: "/login", component: Login },
    { path: "/shop", component: Shop },
    //{ path: "*", component: NotFound },
  ];
</script>

<section id="center">
  <NavBar />
  <div class="mt-13">
    <Router {routes} />
  </div>
</section>
