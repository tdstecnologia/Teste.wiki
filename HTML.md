```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="~/lib/twitter-bootstrap/css/bootstrap.min.css" rel="stylesheet" />
    @RenderSection("scripts", false)
    <title>@ViewBag.Title</title>
</head>
<body>
    <div class="container-fluid">
        <div class="col-6 offset-3">
            @RenderBody()
        </div>
    </div>
</body>
</html>




@model Pessoa
@{ Layout = "_Layout"; }

<div class="bg-primary panel-body"><h2>Pessoa</h2></div>
<table class="table table-condensed table-bordered table-striped">
    <tr><th>ID:</th><td>@Model.PessoaId</td></tr>
    <tr><th>Nome:</th><td>@Model.Nome</td></tr>
    <tr><th>Sobrenome:</th><td>@Model.Sobrenome</td></tr>
    <tr><th>Permissão:</th><td>@Model.Permissao</td></tr>
    <tr><th>Cidade:</th><td>@Model.EnderecoCasa?.Cidade</td></tr>
    <tr><th>País:</th><td>@Model.EnderecoCasa?.Pais</td></tr>
</table>

@using ProAspNetCoreMvcModelBinding.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```