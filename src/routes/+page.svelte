<script>

    import { ethers } from "ethers";
    import { Button, Input, Select, Range, Modal, Label, Alert, ButtonGroup, Card, Badge, Spinner, Progressbar } from "flowbite-svelte";
    import SelectorToken from "./SelectorToken.svelte";
    import JSConfetti from 'js-confetti';
    import { Notyf } from 'notyf';
    import 'notyf/notyf.min.css';
    import { Report } from 'notiflix/build/notiflix-report-aio';
    import { Block } from 'notiflix/build/notiflix-block-aio';
    import contractABI from "../SoftwareLicencias.json";
    import { onMount } from 'svelte';
    import { InfoCircleSolid } from "flowbite-svelte-icons";
    import { Notify } from "notiflix";


    let ClienteTotalReferidos = $state("");
    let ClienteSaldoDelReferente_USDC  = $state("");
    let ClienteSaldoDelReferente_USDT = $state("");
    let ClienteSaldoDelReferente_DAI = $state("");
    let ClientesSaldoTotal = $state("");
    let soporteModal = $state(false);


   // Estados
   let estadoVerificacion = $state(null);
    let mensajeError = $state('');

    let tieneLicencia = $state(false);

    let informacionLicencia = null;

    let error = null;
    
    let ClientefechaInicio = $state("");
    let ClienteFechaExpira = $state("");

    let ClientefechaInicioContar = $state("");
    let ClienteFechaExpiraContar = $state("");

    let ClienteMeses = $state("");
    let ClientePrecio = $state("");
    let ClientePlan = $state("");
    let ClienteActivo = $state("");
    let ClienteCodigoReferidos = $state("");

    let gananciaWalletReferido = $state("");
    let botonRetirarReferido = $state(false);

    // Datos de ejemplo
    const datosEjemplo = {
        FechaInicio: 1696118400,
        FechaExpira: 1704038400,
        meses: 3,
        precio: 5000000000000000000n,
        plan: "Plan Premium",
        activa: true
    };
    
    onMount(async () => {
        await cargarInformacionLicencia();
    });
    
    async function cargarInformacionLicencia() {
        try {
            cargando = true;
            error = null;
            
            // Simulando llamada a contrato
            await new Promise(resolve => setTimeout(resolve, 1500));
            informacionLicencia = datosEjemplo;
            
        } catch (err) {
            console.error('Error cargando información:', err);
            error = 'No se pudo cargar la información de la licencia';
        } finally {
            cargando = false;
        }
    }
    
    function formatearFecha(timestamp) {
        return new Date(timestamp * 1000).toLocaleDateString('es-ES', {
            year: 'numeric',
            month: 'long',
            day: 'numeric'
        });
    }
    
    function formatearPrecio(precio) {
        const eth = Number(precio) / 1e18;
        return `${eth.toFixed(4)} ETH`;
    }
    
    function diasRestantes(fechaExpira) {
        // fechaExpira es un Date object, usar getTime() para obtener milisegundos
        const ahora = Date.now(); // ya está en milisegundos
        const expiraMs = fechaExpira.getTime(); // convertir Date a milisegundos
        const dias = Math.ceil((expiraMs - ahora) / (1000 * 60 * 60 * 24));
        return dias > 0 ? dias : 0;
    }

    function calcularProgreso(fechaInicio, fechaExpira) {
        // Ambas son Date objects, convertir a milisegundos
        const ahora = Date.now();
        const inicioMs = fechaInicio.getTime();
        const expiraMs = fechaExpira.getTime();
        const total = expiraMs - inicioMs;
        const transcurrido = ahora - inicioMs;
        return Math.min(Math.max((transcurrido / total) * 100, 0), 100);
    }

    let selectorAbierto = $state(false);

    let modalRetiroGananciasReferido = $state(false);
    let referidoTokenSeleccionado = $state("");
    let referidoTokenSaldo = $state(0);
    
    function retirarToken(token,saldo) {

        if( saldo <= 0 ) {
            notyf.error("No tienes suficiente saldo para retirar, puedes ganar criptomonedas promocionando el bot.");
            return;
        }

        selectorAbierto = false;
        referidoTokenSeleccionado = token;
        referidoTokenSaldo = saldo;
        modalRetiroGananciasReferido = true;
    }

    

    function sleep(ms) {
        return new Promise(resolve => setTimeout(resolve, ms));
    }

    const t = {
        "error_codes": {
            "1": "moneda no soportada",
            "2": "wallet no valida",
            "3": "fondos insuficientes",
            "4": "rango 100 a 10000, 100,200,...",
            "5": "Producto debe ser mayor 0",
            "6": "fallo la verificacion de cantidades distribuidas",
            "7": "indices no validos o nombres invalidos",
            "8": "cantidad debe ser menor o igual al saldo del propietario",
            "9": "cantidad debe ser mayor 0",
            "a": "cliente no existe",
            "b": "La cantidad debe ser mayor a 0 USDC",
            "c": "La cantidad debe ser mayor a 0 USDT",
            "d": "La cantidad debe ser mayor a 0 DAI",
            "e": "Para esta version ya no aceptamos nuevas compras",
            "f": "meses deben ser mayor que cero y menor o igual a 12",
            "g": "No permitimos cambios de planes mientras existe una licencia activa",
            "h": "Ya dispone del tiempo maximo del plan, renueve cuando expire",
            "i": "plan no existe",
            "j": "Plan no disponible",
            "k": "Referidos desactivado temporalmente",
            "l": "codigo no existe",
            "m": "codigo no usable",
            "n": "codigo no valido",
            "o": "Lo sentimos experimentamos problemas tecnicos",
            "p": "monto insuficiente para pagar",
            "q": "No es necesario agregar fondos, no hay descuadre en USDC",
            "r": "No es necesario agregar fondos, no hay descuadre en USDT",
            "s": "No es necesario agregar fondos, no hay descuadre en DAI",
            "t": "Lo sentimos ya no aceptamos USDC como forma de pago",
            "u": "Lo sentimos ya no aceptamos USDT como forma de pago",
            "v": "Lo sentimos ya no aceptamos DAI como forma de pago",
            "w": "Transaccion fallida",
            "x": "El referido debe ser diferente de la direccion del comprador.",
            "z": "Desabilitado por seguridad",
            "a1": "Licencia ya transferida",
            "a2": "Licencia ya comprada"
        }
    };

    let abiERC20 = [
    "function allowance(address owner, address spender) view returns (uint256)",
    "function transferFrom(address from, address to, uint256 amount) returns (bool)",
    "function decimals() view returns (uint256)",
    "function approve(address spender, uint256 amount) returns (bool)"
    ];

    let codigoReferidoReal = "";

    let seccion = $state(0);

    const jsConfetti = new JSConfetti();
    const notyf = new Notyf({duration:8000,dismissible:true});

    let seleccionado = $state("USDT");
    let monto = $state(0);
    let total = $state(0);
    let walletConectada = $state(false);
    let direccionWallet = $state("");
    let cargando = $state(false);
    let codigoreferido = $state("");

    let meses = $state(1);
    let signer = null;
    let provider;
    let contrato;
    let abi = contractABI.abi;

    let DireccionUSDC = "0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d";
    let DireccionUSDT = "0x55d398326f99059ff775485246999027b3197955";
    let DireccionDAI = "0x1af3f329e8be154074d8769d1ffa4ee058b1dbc3";
    let DireccionContrato = "0x26CAec4142c870b5A193e7bE36A7D65133eE9B4b";

    
    // Precios de los productos
    const productos = $state([
        { id: "Licencia RsMiniBot v1.0.7", nombre: "Licencia RsMiniBot v1.0.7", precio: 0, descripcion: "Acceso completo al bot de trading" },
    ]);
    
    let productoSeleccionado = $state(productos[0]);
    let descuento = $state(0);
    let gananciaReferidos = $state(0);

    let USDC_Contract = null;
    let DAI_Contract = null;
    let USDT_Contract = null;

    // Conectar MetaMask
    async function conectarWallet() {
        if (typeof window.ethereum !== 'undefined') {
            try {
                cargando = true;
                provider = new ethers.BrowserProvider(window.ethereum);
                provider.pollingInterval = 10000;
                signer = await provider.getSigner();

                await sleep(50);
                const accounts = await provider.send("eth_requestAccounts", []);

                direccionWallet = accounts[0];
                gananciaWalletReferido = direccionWallet;

                contrato = new ethers.Contract(DireccionContrato, abi, signer);
                USDC_Contract = new ethers.Contract(DireccionUSDC, abiERC20, signer);
                DAI_Contract = new ethers.Contract(DireccionDAI, abiERC20, signer);
                USDT_Contract = new ethers.Contract(DireccionUSDT, abiERC20, signer);

                try {

                    await sleep(50);
                    let planesReales = await contrato.PlanesDisponibles();
                
                    if( planesReales !== undefined ) {
                    
                    productos[0].precio = Number(planesReales[0]);
                    productos[0].id = planesReales[1];

                    descuento = Number(planesReales[2]) / 100;
                    gananciaReferidos = Number(planesReales[3]) / 100;

                    }else{
                        notyf.error("Lo sentimos los planes no estan disponibles por los momentos");
                    }

                } catch(e) {
                    console.log(e);
                    notyf.error("Error al obtener los planes disponibles.");
                }

                try {

                    await sleep(50);
                    let tienel = await contrato.InfoUsuario();
                    tieneLicencia = tienel[2];

                } catch(e) {
                    notyf.error("Error al verificar si tiene suscripcion");
                }

                walletConectada = true;
            } catch (error) {
                console.log("Error conectando wallet:", error);
                notyf.error("Error al conectar la wallet");
            } finally {
                cargando = false;
            }
        } else {
            notyf.error("Por favor instala MetaMask");
        }
    }
    
    // Procesar pago
    async function procesarPago() {
        if (!walletConectada) {
            notyf.error("Por favor conecta tu wallet primero");
            return;
        }
        
        if (!monto || parseFloat(monto) <= 0) {
            notyf.error("Por favor ingresa un monto válido");
            return;
        }
        
        
        if( codigoreferido.length > 0 ) {
            codigoReferidoReal = codigoreferido;
        }else{
            codigoReferidoReal = "0x0000000000000000000000000000000000000000";
        }

        try {
            cargando = true;

            switch(seleccionado) {
            case "USDT":
            {   
                
                let cantidad = ethers.parseUnits(total.toString(), await USDT_Contract.decimals());
                
                let MonedaUSDT = ethers.solidityPackedKeccak256(["string"], ["usdt"]);

                try {
                    const tx = await USDT_Contract.approve(DireccionContrato, cantidad);
                    await tx.wait(); // Esperar a que la transacción se confir                    
                } catch (error) {
                    console.log(error);
                    notyf.error("Se necesita aprovacion para realizar el pago");
                    cargando = false;
                    return;
                }
                
                try {

                    contrato.once('NuevaCompra',async (cliente,plan,meses,monto,fechainio,fechaExpira)=> {

                            jsConfetti.addConfetti();

                            let fechaIni = new Date(Number(fechainio)*1000).toLocaleDateString();

                            let fechaExp = new Date(Number(fechaExpira)*1000).toLocaleDateString();

                            Report.success(
                                'Compra Exitosa',
                                `Cliente: ${cliente.substring(0, 6)}...${cliente.substring(cliente.length - 4)}<br/>Plan: ${plan}<br/>Meses: ${Number(meses)}<br/>Monto: ${Number(monto)}$<br/>Fecha Inicio de suscripcion: ${fechaIni}<br/>Fecha fin de suscripcion: ${fechaExp}<br/><br/>Diríjase a la sección de validar licencia para empezar a usar el software. Muchas gracias por su compra.`,
                                'Aceptar',
                                {
                                    messageMaxLength: 5000,
                                    plainText: false,
                                }
                            );

                            try {

                                await sleep(1000);
                                let tienel = await contrato.InfoUsuario();
                                tieneLicencia = tienel[2];

                            } catch(e) {
                                notyf.error("Error al verificar si tiene suscripcion");
                            }

                            cargando = false;
                    });

                    let tx2 = await contrato.PagarLicencia(MonedaUSDT,codigoReferidoReal);
                    await tx2.wait();

                    try {

                        await sleep(7000);
                        let tienel = await contrato.InfoUsuario();
                        tieneLicencia = tienel[2];

                    } catch(e) {
                        notyf.error("Error al verificar si tiene suscripcion");
                    }

                    cargando = false;
                
                }catch(e) {
                    notyf.error( e.info.error.data.data.reason.length==1? t["error_codes"][e.info.error.data.data.reason] : e.info.error.data.data.reason );
                    cargando = false;
                }

            }
            break;
            case "USDC":
            {
                let cantidad = ethers.parseUnits(total.toString(), await USDC_Contract.decimals());
                
                const MonedaUSDC = ethers.solidityPackedKeccak256(["string"], ["usdc"]);

                try {
                    const tx = await USDC_Contract.approve(DireccionContrato, cantidad);
                    await tx.wait(); // Esperar a que la transacción se confir
                } catch (error) {
                    console.log(error);
                    notyf.error("Se necesita aprovacion para realizar el pago");
                    cargando = false;
                    return;
                }

                setTimeout( async ()=>{
                    try{

                        contrato.once('NuevaCompra',async (cliente,plan,meses,monto,fechainio,fechaExpira)=> {

                                jsConfetti.addConfetti();

                                let fechaIni = new Date(Number(fechainio)*1000).toLocaleDateString();

                                let fechaExp = new Date(Number(fechaExpira)*1000).toLocaleDateString();

                                Report.success(
                                    'Compra Exitosa',
                                    `Cliente: ${cliente.substring(0, 6)}...${cliente.substring(cliente.length - 4)}<br/>Plan: ${plan}<br/>Meses: ${Number(meses)}<br/>Monto: ${Number(monto)}$<br/>Fecha Inicio de suscripcion: ${fechaIni}<br/>Fecha fin de suscripcion: ${fechaExp}<br/><br/>Diríjase a la sección de validar licencia para empezar a usar el software. Muchas gracias por su compra.`,
                                    'Aceptar',
                                    {
                                        messageMaxLength: 5000,
                                        plainText: false,
                                    }
                                );

                                try {

                                    await sleep(1000);
                                    let tienel = await contrato.InfoUsuario();
                                    tieneLicencia = tienel[2];

                                } catch(e) {
                                    notyf.error("Error al verificar si tiene suscripcion");
                                }

                                cargando = false;
                        });

                        let tx2 = await contrato.PagarLicencia(MonedaUSDC,codigoReferidoReal)
                        await tx2.wait();

                        try {

                            await sleep(7000);
                            let tienel = await contrato.InfoUsuario();
                            tieneLicencia = tienel[2];

                        } catch(e) {
                            notyf.error("Error al verificar si tiene suscripcion");
                        }

                        cargando = false;
                    
                    
                    }catch(e) {
                        notyf.error( e.info.error.data.data.reason.length==1? t["error_codes"][e.info.error.data.data.reason] : e.info.error.data.data.reason );
                        cargando = false;
                    }
                },1000);
        
            }
            break;
            case "DAI":
            {
                let cantidad = ethers.parseUnits(total.toString(), await DAI_Contract.decimals());
                
                const MonedaDAI = ethers.solidityPackedKeccak256(["string"], ["dai"]);

                try {
                    const tx = await DAI_Contract.approve(DireccionContrato, cantidad);
                    await tx.wait(); // Esperar a que la transacción se confir    
                } catch (error) {
                    console.log(error);
                    notyf.error("Se necesita aprovacion para realizar el pago");
                    cargando = false;
                    return;
                }

                setTimeout( async ()=>{
                    try{

                        contrato.once('NuevaCompra',async (cliente,plan,meses,monto,fechainio,fechaExpira)=> {

                                jsConfetti.addConfetti();

                                let fechaIni = new Date(Number(fechainio)*1000).toLocaleDateString();

                                let fechaExp = new Date(Number(fechaExpira)*1000).toLocaleDateString();

                                Report.success(
                                    'Compra Exitosa',
                                    `Cliente: ${cliente.substring(0, 6)}...${cliente.substring(cliente.length - 4)}<br/>Plan: ${plan}<br/>Meses: ${Number(meses)}<br/>Monto: ${Number(monto)}$<br/>Fecha Inicio de suscripcion: ${fechaIni}<br/>Fecha fin de suscripcion: ${fechaExp}<br/><br/>Diríjase a la sección de validar licencia para empezar a usar el software. Muchas gracias por su compra.`,
                                    'Aceptar',
                                    {
                                        messageMaxLength: 5000,
                                        plainText: false,
                                    }
                                );

                                try {

                                    await sleep(1000);
                                    let tienel = await contrato.InfoUsuario();
                                    tieneLicencia = tienel[2];

                                } catch(e) {
                                    notyf.error("Error al verificar si tiene suscripcion");
                                }

                                cargando = false;
                        });

                        let tx2 = await contrato.PagarLicencia(MonedaDAI,codigoReferidoReal)
                        await tx2.wait();

                        try {

                            await sleep(7000);
                            let tienel = await contrato.InfoUsuario();
                            tieneLicencia = tienel[2];

                        } catch(e) {
                            notyf.error("Error al verificar si tiene suscripcion");
                        }

                        cargando = false;

                    }catch(e) {
                        notyf.error( e.info.error.data.data.reason.length==1? t["error_codes"][e.info.error.data.data.reason] : e.info.error.data.data.reason );
                        cargando = false;
                    }
                },1000);

            }
            break;
            }

        } catch (error) {
            console.log("Error en el pago:", error);
            notyf.error("Error al procesar el pago");
            cargando = false;
        }
    }

    async function verSuscripcion () {
        seccion=1
        
        await contrato.InfoUsuario().then(async o=>{

        /*
        0 = licencia[msg.sender].precio,
        1 = licencia[msg.sender].plan,
        2 = licencia[msg.sender].activa,
        
        3 = licencia[msg.sender].totalReferidos,
        4 = licencia[msg.sender].SaldoDelReferente_USDC,
        5 = licencia[msg.sender].SaldoDelReferente_USDT,
        6 = licencia[msg.sender].SaldoDelReferente_DAI,
        7 = MensajeParaMigracion
        */

        ClientePrecio = o[0]; // 0 = licencia[msg.sender].precio,
        ClientePlan = o[1]; // 1 = licencia[msg.sender].plan,
        ClienteActivo = o[2]; // 2 = licencia[msg.sender].activa,
        ClienteCodigoReferidos = direccionWallet;

        ClienteTotalReferidos = Number(o[3]).toString(); // 3 = licencia[msg.sender].totalReferidos,

        ClienteSaldoDelReferente_USDC = parseFloat( ethers.formatUnits( Number(o[4]).toString(), await USDC_Contract.decimals()));
        ClienteSaldoDelReferente_USDT = parseFloat( ethers.formatUnits( Number(o[5]).toString(), await USDT_Contract.decimals()));
        ClienteSaldoDelReferente_DAI = parseFloat(  ethers.formatUnits( Number(o[6]).toString(), await DAI_Contract.decimals() ));
        ClientesSaldoTotal = ClienteSaldoDelReferente_USDC + ClienteSaldoDelReferente_USDT + ClienteSaldoDelReferente_DAI;
                    
        }).catch(e=>{
            console.log(e);
            notyf.error("No se logro obtener la informacion de la suscripcion");
        });

    }
    

    async function verReferidos () {
        seccion=3
        
        await contrato.InfoUsuario().then(async o=>{

        /*
        0 = licencia[msg.sender].precio,
        1 = licencia[msg.sender].plan,
        2 = licencia[msg.sender].activa,

        3 = licencia[msg.sender].totalReferidos,
        4 = licencia[msg.sender].SaldoDelReferente_USDC,
        5 = licencia[msg.sender].SaldoDelReferente_USDT,
        6 = licencia[msg.sender].SaldoDelReferente_DAI,
        7 = MensajeParaMigracion
        */

        ClientePrecio = o[0]; // 0 = licencia[msg.sender].precio,
        ClientePlan = o[1]; // 1 = licencia[msg.sender].plan,
        ClienteActivo = o[2]; // 2 = licencia[msg.sender].activa && block.timestamp < licencia[msg.sender].FechaExpira,
        ClienteCodigoReferidos = direccionWallet;

        ClienteTotalReferidos = Number(o[3]).toString(); // 3 = licencia[msg.sender].totalReferidos,

        ClienteSaldoDelReferente_USDC = parseFloat( ethers.formatUnits( Number(o[4]).toString(), await USDC_Contract.decimals())  );
        ClienteSaldoDelReferente_USDT = parseFloat( ethers.formatUnits( Number(o[5]).toString(), await USDT_Contract.decimals())  );
        ClienteSaldoDelReferente_DAI = parseFloat(  ethers.formatUnits( Number(o[6]).toString(), await DAI_Contract.decimals()) );
        ClientesSaldoTotal = ClienteSaldoDelReferente_USDC + ClienteSaldoDelReferente_USDT + ClienteSaldoDelReferente_DAI;
                    
        }).catch(e=>{
            console.log( e );
            notyf.error("No se logro obtener la informacion de la suscripcion");
        });

    }

    // Actualizar monto cuando cambia el producto
    $effect(() => {
        monto = productoSeleccionado.precio.toString();
        total = Number(monto) * meses;
    });
</script>

<div class="min-h-screen bg-gray-50">
    <!-- Header -->
    <header class="bg-white border-b border-gray-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center">
                    <div class="text-2xl font-bold text-gray-900"></div>
                </div>
                <div class="flex items-center space-x-4">
                    {#if walletConectada}
                        <div class="flex items-center space-x-2 bg-green-50 px-3 py-2 rounded-lg">
                            <div class="w-2 h-2 bg-green-500 rounded-full"></div>
                            <span class="text-sm font-medium text-green-700">
                                {direccionWallet.substring(0, 6)}...{direccionWallet.substring(direccionWallet.length - 4)}
                            </span>
                        </div>
                    {:else}
                        <Button onclick={conectarWallet} disabled={cargando} color="light">
                            {#if cargando}
                                <i class="fas fa-spinner fa-spin mr-2"></i>
                                Conectando...
                            {:else}
                                <i class="fab fa-ethereum mr-2"></i>
                                Conectar Wallet
                            {/if}
                        </Button>
                    {/if}
                </div>
            </div>
        </div>
    </header>

    <main class="max-w-5xl mx-auto mb-8 px-4 sm:px-6 lg:px-8">
    
    {#if walletConectada == true }
        <div class="flex justify-center items-center p-2">
            <ButtonGroup class="*:ring-primary-700!">
            <Button onclick={()=>{seccion=0}}>Pagar</Button>
            <Button onclick={()=>verReferidos()}>Referidos</Button>
            {#if tieneLicencia == true}
            <Button onclick={()=>verSuscripcion()}>Suscripcion</Button>
            <Button onclick={()=>{seccion=2}}>Verificar Licencia</Button>
            {/if}
            </ButtonGroup>
        </div>
    {/if}

{#if seccion === 3}

<div class="min-h-screen from-blue-50 to-indigo-50 ">
    <div class="container mx-auto px-4 w-full">

        <!-- Sección de Referidos -->
        <div class="max-w-6xl mx-auto mb-8">
            <div class="bg-gradient-to-r from-purple-500 to-indigo-600 rounded-2xl shadow-xl p-6 text-white">
                <div class="flex flex-col lg:flex-row items-center justify-between">
                    <!-- Información -->
                    <div class="flex-1 mb-4 lg:mb-0">
                        <div class="flex items-center mb-3">
                            <svg class="w-6 h-6 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1"/>
                            </svg>
                            <h3 class="text-xl font-bold">Programa de Referidos</h3>
                        </div>
                        <p class="text-purple-100 mb-4">
                            <span class="font-semibold">Este es tu código de referido:</span> 
                            Gana {gananciaReferidos}% de comision por cada venta referida
                        </p>
                        <div class="flex flex-wrap items-center gap-6">
                            <!-- Código de Referido -->
                            <div 
                                class="bg-white bg-opacity-20 backdrop-blur-sm rounded-lg px-4 py-3 w-[500px] max-w-[500px] overflow-hidden cursor-pointer"
                                onclick={ () => {
                                    navigator.clipboard.writeText(ClienteCodigoReferidos).then(() => {
                                        const notyf = new Notyf();
                                        notyf.success('Código copiado al portapapeles');
                                    })
                                }}
                            >
                                <span class="font-mono font-bold text-lg text-black">{ClienteCodigoReferidos ?? "Cargando..."}</span>
                            </div>
                            
                            <!-- Estadísticas Detalladas -->
                            <div class="flex items-center space-x-6">
                                <div class="text-center">
                                    <p class="text-purple-200 text-sm">Total</p>
                                    <p class="font-bold text-lg">${ClientesSaldoTotal}</p>
                                </div>
                                <div class="h-8 w-px bg-purple-400"></div>
                                <div class="text-center">
                                    <p class="text-purple-200 text-sm">USDT</p>
                                    <p class="font-bold">${ClienteSaldoDelReferente_USDC}</p>
                                </div>
                                <div class="text-center">
                                    <p class="text-purple-200 text-sm">USDC</p>
                                    <p class="font-bold">${ClienteSaldoDelReferente_USDT}</p>
                                </div>
                                <div class="text-center">
                                    <p class="text-purple-200 text-sm">DAI</p>
                                    <p class="font-bold">${ClienteSaldoDelReferente_DAI}</p>
                                </div>
                                <div class="h-8 w-px bg-purple-400"></div>
                                <div class="text-center">
                                    <p class="text-purple-200 text-sm">Referidos</p>
                                    <p class="font-bold text-lg">{ClienteTotalReferidos}</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Botón de Retirar con Selector -->
                    <div class="flex-shrink-0 relative" class:open={selectorAbierto}>
                        <button class="bg-white text-purple-600 hover:bg-gray-100 font-semibold py-3 px-6 rounded-xl 
                                    transition-all duration-200 transform hover:scale-105 shadow-lg
                                    flex items-center space-x-2"
                                onclick={() => selectorAbierto = !selectorAbierto}>
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1"/>
                            </svg>
                            <span>Retirar Ganancias</span>
                            <svg class="w-4 h-4 transition-transform" class:rotate-180={selectorAbierto} 
                                fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </button>
                        
                        <!-- Selector de Tokens -->
                        {#if selectorAbierto}
                            <div class="absolute top-full right-0 mt-2 w-48 bg-white rounded-xl shadow-2xl border border-gray-200 z-10 overflow-hidden">
                                {#each [
                                    { symbol: 'USDT', amount: ClienteSaldoDelReferente_USDC, logo: '/USDT.png' },
                                    { symbol: 'USDC', amount: ClienteSaldoDelReferente_USDT, logo: '/USDC.png' },
                                    { symbol: 'DAI', amount: ClienteSaldoDelReferente_DAI, logo: '/DAI.png' }
                                ] as token}
                                    <button class="w-full px-4 py-3 hover:bg-gray-50 transition-colors duration-150 
                                                flex items-center justify-between border-b border-gray-100 last:border-b-0"
                                            onclick={() => retirarToken(token.symbol,token.amount)}>
                                        <div class="flex items-center space-x-3">
                                            <img src={token.logo} alt={token.symbol} class="w-6 h-6 rounded-full" />
                                            <span class="font-semibold text-gray-900">{token.symbol}</span>
                                        </div>
                                        <span class="text-sm text-gray-600">{token.amount}</span>
                                    </button>
                                {/each}
                            </div>
                        {/if}
                    </div>
                </div>
            </div>
        </div>

    </div>
</div>

<Modal title="Retirar Ganancias" form bind:open={modalRetiroGananciasReferido} >

    <div>
      <Label class="mb-2">Direccion Wallet</Label>
      <Input type="text" bind:value={gananciaWalletReferido} placeholder="0x1234..." required />
    </div>

    <div class="flex items-center justify-center">
    <Button disabled={botonRetirarReferido} onclick={async ()=>{
        let contratoActual = null;
        let monedaActual = null;

        if(referidoTokenSeleccionado=="USDT") {
            monedaActual = ethers.solidityPackedKeccak256(["string"], ["usdt"]);
        }else
        if(referidoTokenSeleccionado=="USDC") {
            monedaActual = ethers.solidityPackedKeccak256(["string"], ["usdc"]);
        }else
        if(referidoTokenSeleccionado=="DAI") {
            monedaActual = ethers.solidityPackedKeccak256(["string"], ["dai"]);
        }

        try {

            await sleep(50);
            botonRetirarReferido=true;
            await contrato.retirarGananciaReferido(monedaActual,gananciaWalletReferido);
            botonRetirarReferido=false;
            modalRetiroGananciasReferido = false;
            verReferidos();

        } catch(e) {
            console.log(e);
            botonRetirarReferido=false;
            modalRetiroGananciasReferido = false;
            notyf.error("Error al retirar intentalo de nuevo.");
        }
        
    }} color="green">Retirar {referidoTokenSaldo} {referidoTokenSeleccionado}</Button>
    </div>

</Modal>

{/if}

{#if seccion === 2}
<div class="min-h-screen from-blue-50 to-indigo-50 py-8">
    <div class="container mx-auto px-4 max-w-4xl">
        <!-- Header -->
        <div class="text-center mb-12">
            <div class="inline-flex items-center justify-center w-20 h-20 bg-white rounded-2xl shadow-lg mb-4">
                <svg class="w-10 h-10 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                </svg>
            </div>
            <h1 class="text-4xl font-bold text-gray-900 mb-3">Verificar Licencia</h1>
            <p class="text-xl text-gray-600 max-w-2xl mx-auto">
                Accede al Bot de Trading con tu licencia activa
            </p>
        </div>

        <!-- Contenido Principal -->
        <div class="grid gap-8 lg:grid-cols-2 items-start">
            <!-- Panel de Información -->
            <Card class="rounded-2xl shadow-xl border-0 bg-white p-8">
                <div class="text-center">
                    <div class="w-16 h-16 bg-green-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                        </svg>
                    </div>
                    <h2 class="text-2xl font-bold text-gray-900 mb-4">Bot de Trading</h2>
                    <p class="text-gray-600 mb-6 leading-relaxed">
                        Conecta tu licencia activa para acceder al bot de trading automatizado. 
                        El bot analiza mercados en tiempo real y ejecuta operaciones basadas 
                        en tu estrategia preferida.
                    </p>
                    
                    <div class="space-y-4 text-left">
                        <div class="flex items-center space-x-3 p-3 bg-blue-50 rounded-lg">
                            <svg class="w-5 h-5 text-blue-600 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            <span class="text-gray-700">Trading 24/7 automático</span>
                        </div>
                        <div class="flex items-center space-x-3 p-3 bg-blue-50 rounded-lg">
                            <svg class="w-5 h-5 text-blue-600 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            <span class="text-gray-700">Múltiples estrategias disponibles</span>
                        </div>
                        <div class="flex items-center space-x-3 p-3 bg-blue-50 rounded-lg">
                            <svg class="w-5 h-5 text-blue-600 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            <span class="text-gray-700">Análisis de mercado en tiempo real</span>
                        </div>
                    </div>
                </div>
            </Card>

            <!-- Panel de Verificación -->
            <Card class="rounded-2xl shadow-xl border-0 bg-white p-8">
                <div class="text-center">
                    <div class="w-16 h-16 bg-blue-100 rounded-2xl flex items-center justify-center mx-auto mb-4">
                        <svg class="w-8 h-8 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
                        </svg>
                    </div>
                    <h2 class="text-2xl font-bold text-gray-900 mb-2">Verificar Acceso</h2>
                    <p class="text-gray-600 mb-8">
                        Presiona este botón para verificar tu licencia y acceder al bot de trading. 
                        <span class="font-semibold text-blue-600">Asegúrate que la aplicación del bot está abierta</span>.
                    </p>

                    <!-- Botón de Verificación -->
                    <div class="space-y-4">
                        <button class="w-full bg-gradient-to-r from-green-500 to-emerald-600 hover:from-green-600 hover:to-emerald-700 
                                    text-white font-bold py-4 px-8 rounded-2xl shadow-lg transition-all duration-200 
                                    transform hover:scale-105 flex items-center justify-center space-x-3"
                                onclick={async ()=>{

                                    fetch("/validarSuscripcion",{
                                        method:'POST',
                                        headers:{'Content-Type':'application/json'},
                                        body:JSON.stringify({'wallet':direccionWallet}) 
                                    }).then(async o=>{
                                        let p = await o.json();
                                        if( o.status == 200 ) {
                                            notyf.success( p.msg );
                                        }else{
                                            notyf.error( p.msg );
                                        }
                                    }).catch(e=>{
                                        notfy.error( e.message );
                                    });
                                    
                                }}>
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                            </svg>
                            <span class="text-lg">Verificar Licencia y Conectar Bot</span>
                        </button>

                        <!-- Estado de Verificación -->
                        {#if estadoVerificacion === 'cargando'}
                            <div class="flex items-center justify-center space-x-3 p-4 bg-blue-50 rounded-xl">
                                <Spinner size="sm" class="text-blue-600" />
                                <span class="text-blue-700 font-medium">Verificando licencia...</span>
                            </div>
                        {:else if estadoVerificacion === 'exito'}
                            <Alert color="green" class="rounded-xl border-l-4 border-green-500">
                                <div class="flex items-center">
                                    <svg class="w-5 h-5 text-green-500 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                                    </svg>
                                    <div>
                                        <span class="font-semibold">¡Licencia verificada!</span> Conectando con el bot de trading...
                                    </div>
                                </div>
                            </Alert>
                        {:else if estadoVerificacion === 'error'}
                            <Alert color="red" class="rounded-xl border-l-4 border-red-500">
                                <div class="flex items-center">
                                    <svg class="w-5 h-5 text-red-500 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                    </svg>
                                    <div>
                                        <span class="font-semibold">Error de verificación:</span> {mensajeError}
                                    </div>
                                </div>
                            </Alert>
                        {/if}

                        <!-- Información Adicional -->
                        <div class="bg-yellow-50 border border-yellow-200 rounded-xl p-4 mt-6">
                            <div class="flex items-start space-x-3">
                                <svg class="w-5 h-5 text-yellow-600 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/>
                                </svg>
                                <div class="text-sm text-yellow-800">
                                    <p class="font-semibold mb-1">Requisitos:</p>
                                    <ul class="list-disc list-inside space-y-1">
                                        <li>Licencia activa y vigente</li>
                                        <li>Aplicación del bot ejecutándose</li>
                                        <li>Conexión a internet estable</li>
                                        <li>Wallet conectada y autorizada</li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </Card>
        </div>
    </div>
</div>
{/if}

{#if seccion === 1}


<div class="min-h-screen from-blue-50 to-indigo-50 ">
    <div class="container mx-auto px-4 w-full">

        {#if cargando}
            <!-- Loading State Mejorado -->
            <div class="flex justify-center items-center py-20">
                <div class="text-center">
                    <div class="relative">
                        <Spinner size="xl" class="text-blue-600 mb-4" />
                        <div class="absolute inset-0 animate-ping">
                            <Spinner size="xl" class="text-blue-300" />
                        </div>
                    </div>
                    <p class="text-gray-600 text-lg mt-4">Cargando tu información...</p>
                </div>
            </div>
        
        {:else if error}
            <!-- Error State Mejorado -->
            <div class="max-w-2xl mx-auto">
                <Alert color="red" class="mb-6 border-l-4 border-red-500">
                    <div class="flex items-center">
                        <svg class="w-6 h-6 text-red-500 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                        <div>
                            <span class="font-semibold">Error al cargar:</span> {error}
                        </div>
                    </div>
                </Alert>
                <div class="text-center">
                    <Button color="blue" size="lg" on:click={cargarInformacionLicencia} class="rounded-xl">
                        <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                        </svg>
                        Reintentar
                    </Button>
                </div>
            </div>
        
        {:else if informacionLicencia}
            <!-- Contenido Principal Mejorado -->
            <div class="grid gap-8 lg:grid-cols-3">
                <!-- Columna Izquierda - Tarjeta Principal -->
                <div class="lg:col-span-2 space-y-8">
                    <!-- Tarjeta de Estado Principal -->
                    <Card class="rounded-2xl shadow-xl border-0 bg-white overflow-hidden">
                        <div class="relative">
                            <!-- Header con gradiente -->
                            <div class="bg-linear-to-r from-cyan-500 to-blue-500 p-6 text-white">
                                <div class="flex flex-col md:flex-row md:items-center md:justify-between">
                                    <div>
                                        <h2 class="text-2xl font-bold mb-2">{ClientePlan}</h2>
                                        <div class="flex items-center space-x-3">
                                            <Badge color={ClienteActivo ? "green" : "red"} class="bg-white bg-opacity-20 backdrop-blur-sm">
                                                {ClienteActivo ? '🟢 Activa' : '🔴 Inactiva'}
                                            </Badge>
                                            
                                        </div>
                                    </div>
                                    <div class="mt-4 md:mt-0 text-right">
                                        <p class="text-3xl font-bold">{ClientePrecio} $</p>
                                    </div>
                                </div>
                            </div>
                            
                            <!-- Detalles -->
                            <div class="p-6">
                                <h3 class="text-lg font-semibold text-gray-900 mb-4 flex items-center">
                                    <svg class="w-5 h-5 text-gray-600 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                    </svg>
                                    Detalles de la Licencia
                                </h3>
                                <div class="grid grid-cols-1 gap-6">
                                    <div class="w-full">
                                        
                                        <div class="flex items-center space-x-3 p-3 bg-blue-50 rounded-lg">
                                            <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
                                                <svg class="w-5 h-5 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                                </svg>
                                            </div>
                                            <div>
                                                <p class="text-sm text-gray-600">Duración</p>
                                                <p class="font-semibold text-gray-900">De por vida</p>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="w-full">
                                        
                                        <div class="flex items-center space-x-3 p-3 bg-blue-50 rounded-lg">
                                            <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
                                                <svg class="w-5 h-5 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                                </svg>
                                            </div>
                                            <div>
                                                <p class="text-sm text-gray-600">Estado</p>
                                                <p class="font-semibold text-gray-900">{ClienteActivo ? 'Activo' : 'Inactivo'}</p>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </Card>
                </div>

                <!-- Columna Derecha - Sidebar -->
                <div class="space-y-8">
                    <!-- Acciones Rápidas -->
                    <Card class="rounded-2xl shadow-lg border-0 bg-white p-4">
                        <h3 class="text-lg font-semibold text-gray-900 mb-4 flex items-center">
                            <svg class="w-5 h-5 text-gray-600 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                            </svg>
                            Acciones Rápidas
                        </h3>
                        <div class="space-y-3">
                        
                                <Button onclick={()=>{seccion=2}} color="dark" class="w-full justify-center rounded-xl py-3">
                                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                    </svg>
                                    Verificar Estado
                                </Button>
                            <!--
                            <Button onclick={() => soporteModal = true} color="light" class="w-full justify-center rounded-xl py-3 border border-gray-200">
                                <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192L5.636 18.364M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                </svg>
                                Soporte Técnico
                            </Button>-->
                        </div>
                    </Card>

                    <!-- Beneficios -->
                    <Card class="rounded-2xl p-4 shadow-lg border-0 bg-gradient-to-br from-indigo-500 to-purple-600 text-white">
                        <h3 class="text-lg font-semibold mb-4 flex items-center">
                            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                            </svg>
                            Beneficios Incluidos
                        </h3>
                        <ul class="space-y-3">
                            {#each [
                                'Acceso completo a todas las funciones',
                                'Certificado de licencia válido',
                                'Acceso a comunidad exclusiva'
                            ] as beneficio}
                                <li class="flex items-center text-sm">
                                    <svg class="w-4 h-4 text-green-300 mr-3 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                                    </svg>
                                    <span class="text-white text-opacity-90">{beneficio}</span>
                                </li>
                            {/each}
                        </ul>
                    </Card>
                </div>
            </div>
        
        {:else}
            <!-- Estado Sin Licencia Mejorado -->
            <div class="max-w-2xl mx-auto">
                <Card class="rounded-2xl shadow-xl border-0 bg-white text-center py-16">
                    <div class="inline-flex items-center justify-center w-24 h-24 bg-blue-100 rounded-3xl mb-6">
                        <svg class="w-12 h-12 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-3">No hay licencia activa</h3>
                    <p class="text-gray-600 text-lg mb-8 max-w-md mx-auto">
                        Actualmente no tienes una licencia activa. Adquiere una para comenzar a utilizar nuestros servicios premium.
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center">
                        <Button color="blue" size="lg" class="rounded-xl px-8">
                            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6"/>
                            </svg>
                            Ver Planes Disponibles
                        </Button>
                        <Button color="light" size="lg" class="rounded-xl px-8 border border-gray-200">
                            Más Información
                        </Button>
                    </div>
                </Card>
            </div>
        {/if}
    </div>
</div>

{#if ClienteFechaExpiraContar && diasRestantes(ClienteFechaExpiraContar) <= 5}
<Alert color="yellow" class="rounded-xl border-l-4 border-yellow-500 shadow-lg w-full">
    <div class="flex items-start">
        <svg class="w-6 h-6 text-yellow-500 mr-3 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
        </svg>
        <div>
            <h4 class="font-bold text-yellow-800">Renovación Próxima</h4>
            <p class="text-yellow-700">Tu licencia expira en {diasRestantes(ClienteFechaExpiraContar)} días. Considera renovar para evitar interrupciones.</p>
        </div>
    </div>
</Alert>
{/if}

{/if}

<style>
    :global(html) {
        color-scheme: light only;
    }
    
    :global(body) {
        background-color: #f9fafb;
        color: #111827;
    }
    
    /* Mejoras visuales */
    .card-hover {
        transition: all 0.3s ease;
    }
    
    .card-hover:hover {
        transform: translateY(-2px);
        box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
    }
</style>

        {#if seccion==0}

        {#if walletConectada == false}
        <Alert color="secondary" class="my-2 text-lg">
        {#snippet icon()}<InfoCircleSolid class="h-5 w-5" />{/snippet}
        Conecta tu wallet para ver los precios o <span class="font-medium">Acceder al bot de trading</span>, el programa de <span class="font-medium">Referidos con el que ganaras criptomonedas</span> promocionando el bot y mas informacion.
        </Alert>
        {/if}

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
            <!-- Panel de Información del Producto -->
            <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
                <h1 class="text-2xl font-bold text-gray-900 mb-2">Completar tu Compra</h1>
                <p class="text-gray-600 mb-6">Selecciona el plan que mejor se adapte a tus necesidades</p>
                
                <!-- Selector de Producto -->
                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-700 mb-3">Seleccionar Plan</label>

                    <div class="space-y-3">
                        {#each productos as producto}
                            <div 
                                class={`border-2 rounded-xl p-4 cursor-pointer transition-all ${
                                    productoSeleccionado.id === producto.id 
                                    ? 'border-blue-500 bg-blue-50' 
                                    : 'border-gray-200 hover:border-gray-300'
                                }`}
                                onclick={() => productoSeleccionado = producto}
                            >
                                <div class="flex justify-between items-center">
                                    <div>
                                        <h3 class="font-semibold text-gray-900">{producto.nombre}</h3>
                                        <p class="text-sm text-gray-600 mt-1">{producto.descripcion}</p>
                                    </div>
                                    <div class="text-right">
                                        <div class="text-lg font-bold text-gray-900">${producto.precio}</div>
                                        <div class="text-sm text-gray-500"></div>
                                    </div>
                                </div>
                            </div>
                        {/each}
                    </div>
                </div>

                <!-- Resumen de Características -->
                <div class="border-t border-gray-200 pt-6">
                    <h3 class="font-semibold text-gray-900 mb-4">Lo que obtienes:</h3>
                    <div class="space-y-3">
                        {#if productoSeleccionado.id === 'Licencia RsMiniBot v1.0.7'}
                            <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Acceso a botones de compra y venta manual
                            </div>
                            <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Precio en tiempo real del par seleccionado
                            </div>
                            <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Compra/venta automática
                            </div>
                            <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Avisos por Telegram
                            </div>
                             <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Licencia de por vida para la version RsMiniBot v1.0.7
                            </div>
                        {:else if productoSeleccionado.id === 'plan estandar'}
                            <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Todas las características del Licencia RsMiniBot v1.0.7
                            </div>
                            <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Compra/venta automática
                            </div>
                            <div class="flex items-center text-lg text-gray-600">
                                <i class="fas fa-check text-green-500 mr-3"></i>
                                Avisos por Telegram
                            </div>
                        {/if}
                    </div>
                </div>


            </div>

            <!-- Panel de Pago -->
            <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-6">
                <h2 class="text-xl font-bold text-gray-900 mb-6">Detalles del Pago</h2>
                
                <!-- Selector de Token -->
                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-700 mb-4">Red: Binance Smart Chain (BSC)</label>

                    <label class="block text-sm font-medium text-gray-700 mb-3">Seleccionar Token</label>
                    <SelectorToken bind:seleccionado />
                </div>

                <!-- codigo referido -->
                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-700 mb-3">Codigo Referido (Se aplicara un descuento a la compra)</label>
                    <div class="relative">
                        <Input 
                            type="text"
                            bind:value={codigoreferido}
                            placeholder="0x1234...."
                            class="pr-20 text-lg"
                            min="0"
                            step="0.01"
                        />
                    </div>
                    <div class="flex justify-between text-sm text-gray-500 mt-2">
                        <span><small class="text-black-500 text-sm">Con un codigo de referido valido obtienes un descuento de</small></span>
                        <span>%{descuento}</span>
                    </div>
                </div>


                <!-- Monto a Pagar -->
                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-700 mb-3">Monto a Pagar</label>
                    <div class="relative">
                        <Input 
                            type="number" 
                            readonly={true}
                            bind:value={total}
                            placeholder="0.00"
                            class="pr-20 text-lg"
                            min="0"
                            step="0.01"
                        />
                        <div class="absolute inset-y-0 right-0 flex items-center pr-3">
                            <span class="text-gray-500 text-sm">{seleccionado}</span>
                        </div>
                    </div>
                    <div class="flex justify-between text-sm text-gray-500 mt-2">
                        <span>Precio en USD: ${total}</span>
                        <span>≈ { total  || '0'} {seleccionado}</span>
                    </div>
                </div>

                <!-- Resumen del Pago -->
                <div class="border-t border-gray-200 pt-4 mb-6">
                    <div class="space-y-3">
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">Producto:</span>
                            <span class="font-medium">{productoSeleccionado.nombre}</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">Precio:</span>
                            <span class="font-medium">${total} USD</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600 w-50">Precio con descuento<br><small>(Solo con Codigo de Referido valido)</small></span>
                            <span class="font-medium mt-2">${ ( descuento==0? total : (total - (total*(descuento/100)) ) )  || '0'} USD</span>
                        </div>
                        <div class="flex justify-between text-sm">
                            <span class="text-gray-600">Método de pago:</span>
                            <span class="font-medium">{seleccionado}</span>
                        </div>
                        <div class="flex justify-between text-lg font-bold border-t border-gray-200 pt-3">
                            <span>Total a pagar:</span>
                            <span>{ total || '0'} {seleccionado}</span>
                        </div>
                    </div>
                </div>

                <!-- Botón de Pago -->
                <Button 
                    onclick={procesarPago}
                    disabled={!walletConectada || cargando}
                    class={`w-full py-3 text-lg font-semibold ${
                        walletConectada 
                        ? 'bg-gradient-to-r from-blue-600 to-purple-600 hover:from-blue-700 hover:to-purple-700' 
                        : 'bg-gray-400 cursor-not-allowed'
                    }`}
                >
                    {#if cargando}
                        <i class="fas fa-spinner fa-spin mr-2"></i>
                        Procesando Pago...
                    {:else}
                        {#if walletConectada}
                            <i class="fab fa-ethereum mr-2"></i>
                            Pagar con {seleccionado}
                        {:else}
                            Conecta tu Wallet para Pagar
                        {/if}
                    {/if}
                </Button>

                <!-- Información de Seguridad -->
                <div class="mt-6 text-center">
                    <div class="flex items-center justify-center space-x-4 text-xs text-gray-500">
                        <div class="flex items-center">
                            <i class="fas fa-shield-alt mr-1"></i>
                            <span>Pago Seguro</span>
                        </div>
                        <div class="flex items-center">
                            <i class="fas fa-lock mr-1"></i>
                            <span>Encriptado</span>
                        </div>
                        <div class="flex items-center">
                            <i class="fas fa-bolt mr-1"></i>
                            <span>Instantáneo</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        {/if}


    </main>
</div>

<!-- Modal -->
<Modal bind:open={soporteModal} title="Guía de uso del Bot de Trading" size="xl">
    <div class="space-y-6">
        <!-- Paso 1 -->
        <div class="flex items-start space-x-4">
            <div class="flex-shrink-0 w-8 h-8 bg-blue-100 rounded-full flex items-center justify-center">
                <span class="text-blue-600 font-bold text-sm">1</span>
            </div>
            <div>
                <h3 class="font-semibold text-gray-900">Configuración inicial</h3>
                <p class="text-gray-600 mt-1">
                    <!-- Tu texto aquí -->
                </p>
            </div>
        </div>

        <!-- Paso 2 -->
        <div class="flex items-start space-x-4">
            <div class="flex-shrink-0 w-8 h-8 bg-green-100 rounded-full flex items-center justify-center">
                <span class="text-green-600 font-bold text-sm">2</span>
            </div>
            <div>
                <h3 class="font-semibold text-gray-900">Selección de estrategia</h3>
                <p class="text-gray-600 mt-1">
                    <!-- Tu texto aquí -->
                </p>
            </div>
        </div>

        <!-- Paso 3 -->
        <div class="flex items-start space-x-4">
            <div class="flex-shrink-0 w-8 h-8 bg-purple-100 rounded-full flex items-center justify-center">
                <span class="text-purple-600 font-bold text-sm">3</span>
            </div>
            <div>
                <h3 class="font-semibold text-gray-900">Gestión de riesgo</h3>
                <p class="text-gray-600 mt-1">
                    <!-- Tu texto aquí -->
                </p>
            </div>
        </div>

        <!-- Paso 4 -->
        <div class="flex items-start space-x-4">
            <div class="flex-shrink-0 w-8 h-8 bg-orange-100 rounded-full flex items-center justify-center">
                <span class="text-orange-600 font-bold text-sm">4</span>
            </div>
            <div>
                <h3 class="font-semibold text-gray-900">Monitoreo y ajustes</h3>
                <p class="text-gray-600 mt-1">
                    <!-- Tu texto aquí -->
                </p>
            </div>
        </div>

        <!-- Componentes adicionales -->
        <div class="bg-gray-50 rounded-lg p-4 mt-6">
            <h4 class="font-semibold text-gray-900 mb-3">Recursos adicionales</h4>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                <Button color="light" class="justify-start">
                    <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
                    </svg>
                    Documentación
                </Button>
                <Button color="light" class="justify-start">
                    <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                    </svg>
                    Preguntas frecuentes
                </Button>
            </div>
        </div>
    </div>

    <!--
    <div slot="footer" class="flex justify-end space-x-3">
        <Button color="alternative" on:click={() => soporteModal = false}>
            Cerrar
        </Button>
        <Button color="blue">
            Contactar soporte
        </Button>
    </div>
    -->
</Modal>

<style>
    :global(.token-selector) {
        background: white;
        border: 1px solid #e5e7eb;
        border-radius: 12px;
        padding: 8px;
    }
    
    :global(.token-option) {
        display: flex;
        align-items: center;
        padding: 12px 16px;
        border-radius: 8px;
        cursor: pointer;
        transition: all 0.2s;
        border: 2px solid transparent;
    }
    
    :global(.token-option:hover) {
        background-color: #f8fafc;
    }
    
    :global(.token-option.active) {
        background-color: #eff6ff;
        border-color: #3b82f6;
    }
    
    :global(.token-icon) {
        width: 32px;
        height: 32px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-right: 12px;
        font-weight: bold;
        color: white;
        font-size: 14px;
    }
</style>