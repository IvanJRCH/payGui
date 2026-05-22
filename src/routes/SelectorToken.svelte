<script>
    export let seleccionado;
    
    const tokens = [
        { 
            id: "USDT", 
            name: "Tether USD", 
            image: "/USDT.png"
        },
        { 
            id: "USDC", 
            name: "USD Coin", 
            image: "/USDC.png"
        },
        { 
            id: "DAI", 
            name: "Dai Stablecoin", 
            image: "/DAI.png"
        }
    ];
</script>

<div class="token-selector">
    <div class="grid grid-cols-3 gap-2">
        {#each tokens as token}
            <div 
                class="token-option {seleccionado === token.id ? 'active' : ''}"
                on:click={() => seleccionado = token.id}
            >
                <div class="flex items-center">
                    <div class="flex-shrink-0 w-10 h-10 rounded-full bg-gray-100 overflow-hidden flex items-center justify-center p-1">
                        <img 
                            src={token.image} 
                            alt={token.name} 
                            class="w-full h-full object-contain" 
                        />
                    </div>
                    <span class="font-medium text-gray-900 ml-3">{token.id}</span>
                </div>
            </div>
        {/each}
    </div>
</div>