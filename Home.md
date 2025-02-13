<h1> Volit Code</h1>

<h2> AplicacaoWeb (Front) </h2>

***

<p style="color: red">Estrutura de Arquivos</p>






<article>
  <div>
    The scoped attribute allows for you to include style elements mid-document.
    Inside rules only apply to the parent element.
  </div>
  <p>
    This text should be black. If it is red your browser does not support the
    scoped attribute.
  </p>
  <section>
    <style scoped>
      p {
        color: red;
      }
    </style>
    <p>This should be red.</p>
  </section>
</article>