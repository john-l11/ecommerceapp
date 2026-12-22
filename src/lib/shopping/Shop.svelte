<script lang="ts">
    import HeaderText from "../../components/HeaderText.svelte";

type Products = {
  name: String
  price: Number
  description: String
  seller: String
}

const products: Products[] = []
const featuredProducts: Products[] = []

/**
 * This function will be used to gather all the products that are stored in the
 * database and then display them to the user.
 */
function getProducts () {
  // make a fetch call to the database to grab all the store products
  
  // place them into an array

  // map them into objects

}
</script>

<div>
<HeaderText>Featured Items</HeaderText>
<!-- This section will be used to test creating a carousel for featured items -->
{#each featuredProducts as fProd}
  <div>
    
  </div>
{/each}
<HeaderText>Browsing section</HeaderText>
{#each products as product}
  <div>

  </div>
{/each}
</div>
