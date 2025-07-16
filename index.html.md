<!DOCTYPE html>

<html lang="pt">

<cabeça>
    <meta charset="UTF-8">
    <meta http-equiv="Compatível com X-UA" content="IE=edge">
    <meta name="viewport" content="largura=largura-do-dispositivo, escala-inicial=1.0">
    <title>Com licença?</title>
</cabeçalho>

<corpo>
    <div id="conteudo">
        <h2>Me desculpe?</h2>
        <div estilo="margem: auto;largura: 170px;">
            <button style="posição: fixo;exibição: bloco;" class="btn" onclick="sim()">SIM</button>
            <button class="btn" onclick="desvia(this)" onmouseover="desvia(this)" style="position: absolute;">NÃO</button>
        </div>
    </div>
</corpo>
<estilo>
    #conteudo {
        fundo: #ff7a7a;
        largura: 100%;
        altura: 100%;
        posição: fixa;
        topo: 0;
        esquerda: 0;
        preenchimento: 10px;
        alinhamento de texto: centro;
        família de fontes: sans-serif;
    }

    .btn {
        fundo: preto;
        cor: branco;
        borda: nenhuma;
        preenchimento: 10px;
        largura: 80px;
        raio da borda: 5px;
    }
</estilo>

<script>
    função sim() {
        alert("Te amo cara de bom! :)");
        // redireciona para um URL após clicar no SIM
        localização.href = "https://www.youtube.com/watch?v=nsIzgELyNaI&list=RDnsIzgELyNaI&start_radio=1";
    }

    função desvia(btn) {
        // btndefine na função
        btn.style.position = 'absoluto';
        btn.style.bottom = geraPosicao(10, 90);
        btn.style.left = geraPosicao(10, 90);
        console.log('opa, desviei...');
    }

    função geraPosicao(min, max) {
        retornar (Math.random() * (máx. - mín.) + mín.) + "%";
    }

</script>

</html>