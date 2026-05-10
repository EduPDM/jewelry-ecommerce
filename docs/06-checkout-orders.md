# ✅ Guia 6: Checkout, Pedidos e Gerenciamento

## Objetivo

Completar o fluxo de compra:
- ✅ Checkout com validação de dados
- ✅ Criar pedidos no banco de dados
- ✅ Reduzir estoque automaticamente
- ✅ Limpar carrinho após compra
- ✅ Histórico de pedidos do cliente
- ✅ Painel admin para gerenciar pedidos
- ✅ Mudar status dos pedidos (Pendente → Enviado → Entregue)

## Passo 1: Criar Serviço de Pedidos

Crie `JewelryEcommerce.Application/Services/OrderService.cs`:

```csharp
using Microsoft.EntityFrameworkCore;
using JewelryEcommerce.Domain.Entities;
using JewelryEcommerce.Infrastructure.Data;
using JewelryEcommerce.Application.Models;

namespace JewelryEcommerce.Application.Services;

public interface IOrderService
{
    Task<Order> CreateOrderAsync(int userId, Cart cart);
    Task<Order> GetOrderByIdAsync(int id);
    Task<List<Order>> GetUserOrdersAsync(int userId);
    Task<List<Order>> GetAllOrdersAsync();
    Task<Order> UpdateOrderStatusAsync(int orderId, OrderStatus status);
    Task<bool> DeleteOrderAsync(int id);
}

public class OrderService : IOrderService
{
    private readonly ApplicationDbContext _context;

    public OrderService(ApplicationDbContext context)
    {
        _context = context;
    }

    /// <summary>
    /// Cria um novo pedido a partir do carrinho
    /// Usa transação para garantir consistência
    /// </summary>
    public async Task<Order> CreateOrderAsync(int userId, Cart cart)
    {
        using (var transaction = await _context.Database.BeginTransactionAsync())
        {
            try
            {
                // Criar o pedido
                var order = new Order
                {
                    UserId = userId,
                    TotalPrice = cart.TotalPrice,
                    Status = OrderStatus.Pending,
                    OrderDate = DateTime.UtcNow
                };

                _context.Orders.Add(order);
                await _context.SaveChangesAsync();

                // Criar itens do pedido e reduzir estoque
                foreach (var cartItem in cart.Items)
                {
                    var product = await _context.Products
                        .FirstOrDefaultAsync(p => p.Id == cartItem.ProductId);

                    if (product == null)
                        throw new Exception($"Produto {cartItem.ProductId} não encontrado");

                    if (product.Stock < cartItem.Quantity)
                        throw new Exception($"Estoque insuficiente para {product.Name}");

                    // Criar item do pedido
                    var orderItem = new OrderItem
                    {
                        OrderId = order.Id,
                        ProductId = product.Id,
                        Quantity = cartItem.Quantity,
                        UnitPrice = product.Price,
                        TotalPrice = cartItem.TotalPrice
                    };

                    _context.OrderItems.Add(orderItem);

                    // Reduzir estoque
                    product.Stock -= cartItem.Quantity;
                    product.UpdatedAt = DateTime.UtcNow;
                    _context.Products.Update(product);
                }

                await _context.SaveChangesAsync();
                await transaction.CommitAsync();

                return order;
            }
            catch (Exception ex)
            {
                await transaction.RollbackAsync();
                throw new Exception($"Erro ao criar pedido: {ex.Message}");
            }
        }
    }

    public async Task<Order> GetOrderByIdAsync(int id)
    {
        return await _context.Orders
            .Include(o => o.User)
            .Include(o => o.Items)
                .ThenInclude(oi => oi.Product)
            .FirstOrDefaultAsync(o => o.Id == id);
    }

    public async Task<List<Order>> GetUserOrdersAsync(int userId)
    {
        return await _context.Orders
            .Where(o => o.UserId == userId)
            .Include(o => o.Items)
                .ThenInclude(oi => oi.Product)
            .OrderByDescending(o => o.OrderDate)
            .ToListAsync();
    }

    public async Task<List<Order>> GetAllOrdersAsync()
    {
        return await _context.Orders
            .Include(o => o.User)
            .Include(o => o.Items)
                .ThenInclude(oi => oi.Product)
            .OrderByDescending(o => o.OrderDate)
            .ToListAsync();
    }

    public async Task<Order> UpdateOrderStatusAsync(int orderId, OrderStatus status)
    {
        var order = await GetOrderByIdAsync(orderId);
        if (order == null)
            return null;

        order.Status = status;
        order.UpdatedAt = DateTime.UtcNow;

        _context.Orders.Update(order);
        await _context.SaveChangesAsync();

        return order;
    }

    public async Task<bool> DeleteOrderAsync(int id)
    {
        var order = await GetOrderByIdAsync(id);
        if (order == null)
            return false;

        _context.Orders.Remove(order);
        await _context.SaveChangesAsync();
        return true;
    }
}
```

## Passo 2: Registrar Serviço de Pedidos

Edite `Program.cs`:

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
```

## Passo 3: Criar Controller de Pedidos

Crie `JewelryEcommerce.Web/Controllers/OrderController.cs`:

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using Microsoft.AspNetCore.Mvc;
using JewelryEcommerce.Application.Services;
using JewelryEcommerce.Domain.Entities;

namespace JewelryEcommerce.Web.Controllers;

public class OrderController : BaseController
{
    private readonly IOrderService _orderService;
    private readonly ICartService _cartService;

    public OrderController(IOrderService orderService, ICartService cartService)
    {
        _orderService = orderService;
        _cartService = cartService;
    }

    [HttpGet]
    public IActionResult Checkout()
    {
        if (!IsAuthenticated())
            return RedirectToAction("Login", "Auth");

        var cart = _cartService.GetCart();
        if (!cart.Items.Any())
            return RedirectToAction("Index", "Catalog");

        return View(cart);
    }

    [HttpPost]
    public async Task<IActionResult> Checkout(string agreeTerms)
    {
        if (!IsAuthenticated())
            return RedirectToAction("Login", "Auth");

        if (agreeTerms != "on")
        {
            ModelState.AddModelError("", "Você deve concordar com os termos");
            var cart = _cartService.GetCart();
            return View(cart);
        }

        try
        {
            var cart = _cartService.GetCart();
            if (!cart.Items.Any())
                return RedirectToAction("Index", "Catalog");

            var userIdStr = GetUserId();
            if (!int.TryParse(userIdStr, out var userId))
                return RedirectToAction("Login", "Auth");

            // Criar pedido
            var order = await _orderService.CreateOrderAsync(userId, cart);

            // Limpar carrinho
            _cartService.ClearCart();

            return RedirectToAction("OrderConfirmation", new { id = order.Id });
        }
        catch (Exception ex)
        {
            ModelState.AddModelError("", $"Erro ao processar pedido: {ex.Message}");
            var cart = _cartService.GetCart();
            return View(cart);
        }
    }

    [HttpGet]
    public async Task<IActionResult> OrderConfirmation(int id)
    {
        var order = await _orderService.GetOrderByIdAsync(id);
        if (order == null)
            return NotFound();

        // Validar se o pedido pertence ao usuário autenticado
        var userIdStr = GetUserId();
        if (!int.TryParse(userIdStr, out var userId) || order.UserId != userId)
            return Unauthorized();

        return View(order);
    }

    [HttpGet]
    public async Task<IActionResult> MyOrders()
    {
        if (!IsAuthenticated())
            return RedirectToAction("Login", "Auth");

        var userIdStr = GetUserId();
        if (!int.TryParse(userIdStr, out var userId))
            return RedirectToAction("Login", "Auth");

        var orders = await _orderService.GetUserOrdersAsync(userId);
        return View(orders);
    }

    [HttpGet]
    public async Task<IActionResult> OrderDetails(int id)
    {
        if (!IsAuthenticated())
            return RedirectToAction("Login", "Auth");

        var order = await _orderService.GetOrderByIdAsync(id);
        if (order == null)
            return NotFound();

        // Validar se o pedido pertence ao usuário autenticado
        var userIdStr = GetUserId();
        if (!int.TryParse(userIdStr, out var userId) || order.UserId != userId)
            return Unauthorized();

        return View(order);
    }

    // ========== ADMIN ONLY ==========

    [HttpGet]
    public async Task<IActionResult> AdminOrders()
    {
        if (!IsAdmin())
            return RedirectToAction("Login", "Auth");

        var orders = await _orderService.GetAllOrdersAsync();
        return View(orders);
    }

    [HttpGet]
    public async Task<IActionResult> AdminOrderDetails(int id)
    {
        if (!IsAdmin())
            return RedirectToAction("Login", "Auth");

        var order = await _orderService.GetOrderByIdAsync(id);
        if (order == null)
            return NotFound();

        return View(order);
    }

    [HttpPost]
    public async Task<IActionResult> UpdateOrderStatus(int id, OrderStatus status)
    {
        if (!IsAdmin())
            return RedirectToAction("Login", "Auth");

        var order = await _orderService.UpdateOrderStatusAsync(id, status);
        if (order == null)
            return NotFound();

        return RedirectToAction("AdminOrderDetails", new { id });
    }

    [HttpPost]
    public async Task<IActionResult> DeleteOrder(int id)
    {
        if (!IsAdmin())
            return RedirectToAction("Login", "Auth");

        var success = await _orderService.DeleteOrderAsync(id);
        if (!success)
            return BadRequest();

        return RedirectToAction("AdminOrders");
    }
}
```

## Passo 4: Criar Views de Checkout

### 📄 `Views/Order/Checkout.cshtml`
```html
@model JewelryEcommerce.Application.Models.Cart

@{
    ViewData["Title"] = "Checkout";
}

<div class="container mt-4">
    <h1 class="mb-4">✅ Checkout</h1>

    <div class="row">
        <!-- Resumo do Carrinho -->
        <div class="col-md-8">
            <div class="card mb-4">
                <div class="card-header bg-primary text-white">
                    <h5>Itens do Pedido</h5>
                </div>
                <div class="card-body">
                    @foreach (var item in Model.Items)
                    {
                        <div class="row mb-3 pb-3 border-bottom">
                            <div class="col-md-1">
                                @if (!string.IsNullOrEmpty(item.ImageUrl))
                                {
                                    <img src="@item.ImageUrl" alt="@item.ProductName" 
                                         class="img-fluid">
                                }
                            </div>
                            <div class="col-md-7">
                                <h6>@item.ProductName</h6>
                                <small class="text-muted">
                                    @item.Quantity x R$ @item.Price.ToString("N2")
                                </small>
                            </div>
                            <div class="col-md-4 text-end">
                                <strong>R$ @item.TotalPrice.ToString("N2")</strong>
                            </div>
                        </div>
                    }
                </div>
            </div>

            <!-- Termos -->
            <div class="card">
                <div class="card-body">
                    <form method="post">
                        <div class="form-check">
                            <input class="form-check-input" type="checkbox" id="agreeTerms" 
                                   name="agreeTerms" required>
                            <label class="form-check-label" for="agreeTerms">
                                Concordo com os <a href="#" target="_blank">Termos de Serviço</a>
                                e <a href="#" target="_blank">Política de Privacidade</a>
                            </label>
                        </div>

                        @if (ViewData.ModelState.Values.Any(x => x.Errors.Any()))
                        {
                            <div class="alert alert-danger mt-3">
                                @foreach (var error in ViewData.ModelState.Values.SelectMany(x => x.Errors))
                                {
                                    <p>@error.ErrorMessage</p>
                                }
                            </div>
                        }

                        <div class="mt-4">
                            <button type="submit" class="btn btn-success btn-lg w-100">
                                💳 Confirmar Pedido
                            </button>
                        </div>
                    </form>

                    <a href="@Url.Action("Cart", "Catalog")" class="btn btn-outline-secondary w-100 mt-2">
                        ← Voltar ao Carrinho
                    </a>
                </div>
            </div>
        </div>

        <!-- Total -->
        <div class="col-md-4">
            <div class="card">
                <div class="card-header bg-dark text-white">
                    <h5>Resumo</h5>
                </div>
                <div class="card-body">
                    <div class="d-flex justify-content-between mb-2">
                        <span>Subtotal:</span>
                        <strong>R$ @Model.TotalPrice.ToString("N2")</strong>
                    </div>
                    <div class="d-flex justify-content-between mb-2">
                        <span>Frete:</span>
                        <strong>R$ 0,00</strong>
                    </div>
                    <hr>
                    <div class="d-flex justify-content-between mb-3">
                        <span>Quantidade de Itens:</span>
                        <strong>@Model.TotalItems</strong>
                    </div>
                    <hr>
                    <h4 class="text-danger text-end">
                        R$ @Model.TotalPrice.ToString("N2")
                    </h4>
                </div>
            </div>
        </div>
    </div>
</div>
```

### 📄 `Views/Order/OrderConfirmation.cshtml`
```html
@model JewelryEcommerce.Domain.Entities.Order

@{
    ViewData["Title"] = "Pedido Confirmado";
}

<div class="container mt-5">
    <div class="text-center mb-4">
        <div style="font-size: 3rem;">✅</div>
        <h1>Pedido Confirmado!</h1>
        <p class="text-muted">Obrigado pela sua compra</p>
    </div>

    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-body">
                    <h5 class="card-title">Informações do Pedido</h5>

                    <div class="row mb-3">
                        <div class="col-md-6">
                            <strong>Número do Pedido:</strong>
                            <p>#@Model.Id</p>
                        </div>
                        <div class="col-md-6">
                            <strong>Data:</strong>
                            <p>@Model.OrderDate.ToString("dd/MM/yyyy HH:mm")</p>
                        </div>
                    </div>

                    <div class="row mb-3">
                        <div class="col-md-6">
                            <strong>Status:</strong>
                            <p>
                                @switch(Model.Status)
                                {
                                    case OrderStatus.Pending:
                                        <span class="badge bg-warning">⏳ Pendente</span>
                                        break;
                                    case OrderStatus.Processing:
                                        <span class="badge bg-info">⚙️ Processando</span>
                                        break;
                                    case OrderStatus.Shipped:
                                        <span class="badge bg-primary">📦 Enviado</span>
                                        break;
                                    case OrderStatus.Delivered:
                                        <span class="badge bg-success">✅ Entregue</span>
                                        break;
                                }
                            </p>
                        </div>
                        <div class="col-md-6">
                            <strong>Total:</strong>
                            <p class="h5 text-danger">R$ @Model.TotalPrice.ToString("N2")</p>
                        </div>
                    </div>

                    <hr>

                    <h6 class="mt-4">Itens do Pedido:</h6>
                    <table class="table table-sm">
                        <thead>
                            <tr>
                                <th>Produto</th>
                                <th>Quantidade</th>
                                <th>Preço</th>
                                <th>Total</th>
                            </tr>
                        </thead>
                        <tbody>
                            @foreach (var item in Model.Items)
                            {
                                <tr>
                                    <td>@item.Product.Name</td>
                                    <td>@item.Quantity</td>
                                    <td>R$ @item.UnitPrice.ToString("N2")</td>
                                    <td>R$ @item.TotalPrice.ToString("N2")</td>
                                </tr>
                            }
                        </tbody>
                    </table>
                </div>
            </div>

            <div class="mt-4">
                <a href="@Url.Action("MyOrders")" class="btn btn-primary w-100 mb-2">
                    📋 Ver Meus Pedidos
                </a>
                <a href="@Url.Action("Index", "Catalog")" class="btn btn-outline-primary w-100">
                    🛍️ Continuar Comprando
                </a>
            </div>
        </div>
    </div>
</div>
```

### 📄 `Views/Order/MyOrders.cshtml`
```html
@model List<JewelryEcommerce.Domain.Entities.Order>

@{
    ViewData["Title"] = "Meus Pedidos";
}

<div class="container mt-4">
    <h1 class="mb-4">📋 Meus Pedidos</h1>

    @if (Model.Any())
    {
        <div class="table-responsive">
            <table class="table table-hover">
                <thead class="table-dark">
                    <tr>
                        <th>#</th>
                        <th>Data</th>
                        <th>Total</th>
                        <th>Status</th>
                        <th>Ações</th>
                    </tr>
                </thead>
                <tbody>
                    @foreach (var order in Model)
                    {
                        <tr>
                            <td>@order.Id</td>
                            <td>@order.OrderDate.ToString("dd/MM/yyyy")</td>
                            <td>R$ @order.TotalPrice.ToString("N2")</td>
                            <td>
                                @switch(order.Status)
                                {
                                    case OrderStatus.Pending:
                                        <span class="badge bg-warning">⏳ Pendente</span>
                                        break;
                                    case OrderStatus.Processing:
                                        <span class="badge bg-info">⚙️ Processando</span>
                                        break;
                                    case OrderStatus.Shipped:
                                        <span class="badge bg-primary">📦 Enviado</span>
                                        break;
                                    case OrderStatus.Delivered:
                                        <span class="badge bg-success">✅ Entregue</span>
                                        break;
                                }
                            </td>
                            <td>
                                <a href="@Url.Action("OrderDetails", new { id = order.Id })" 
                                   class="btn btn-sm btn-outline-primary">
                                    Ver Detalhes
                                </a>
                            </td>
                        </tr>
                    }
                </tbody>
            </table>
        </div>
    }
    else
    {
        <div class="alert alert-info text-center py-5">
            <h4>Você não tem pedidos ainda</h4>
            <a href="@Url.Action("Index", "Catalog")" class="btn btn-primary mt-3">
                🛍️ Começar a Comprar
            </a>
        </div>
    }
</div>
```

### 📄 `Views/Order/AdminOrders.cshtml`
```html
@model List<JewelryEcommerce.Domain.Entities.Order>

@{
    ViewData["Title"] = "Gerenciar Pedidos";
}

<div class="container-fluid mt-4">
    <h1 class="mb-4">📦 Pedidos</h1>

    @if (Model.Any())
    {
        <div class="table-responsive">
            <table class="table table-hover">
                <thead class="table-dark">
                    <tr>
                        <th>#</th>
                        <th>Cliente</th>
                        <th>Email</th>
                        <th>Data</th>
                        <th>Total</th>
                        <th>Status</th>
                        <th>Ações</th>
                    </tr>
                </thead>
                <tbody>
                    @foreach (var order in Model)
                    {
                        <tr>
                            <td>@order.Id</td>
                            <td>@order.User?.FullName</td>
                            <td>@order.User?.Email</td>
                            <td>@order.OrderDate.ToString("dd/MM/yyyy")</td>
                            <td>R$ @order.TotalPrice.ToString("N2")</td>
                            <td>
                                @switch(order.Status)
                                {
                                    case OrderStatus.Pending:
                                        <span class="badge bg-warning">⏳ Pendente</span>
                                        break;
                                    case OrderStatus.Processing:
                                        <span class="badge bg-info">⚙️ Processando</span>
                                        break;
                                    case OrderStatus.Shipped:
                                        <span class="badge bg-primary">📦 Enviado</span>
                                        break;
                                    case OrderStatus.Delivered:
                                        <span class="badge bg-success">✅ Entregue</span>
                                        break;
                                }
                            </td>
                            <td>
                                <a href="@Url.Action("AdminOrderDetails", new { id = order.Id })" 
                                   class="btn btn-sm btn-outline-primary">
                                    Ver
                                </a>
                            </td>
                        </tr>
                    }
                </tbody>
            </table>
        </div>
    }
    else
    {
        <div class="alert alert-info">Nenhum pedido encontrado</div>
    }
</div>
```

## ✅ Projeto Completo!

Parabéns! Seu e-commerce está 100% funcional! 🎉

## Resumo do que foi criado:

✅ **Backend C# com ASP.NET Core**
- Arquitetura em camadas
- Entity Framework Core
- Autenticação JWT
- CRUD completo

✅ **Banco de Dados**
- Tabelas relacionadas
- Migrations automáticas
- Dados iniciais

✅ **Funcionalidades**
- Login/Registro seguro
- Painel administrativo
- Gerenciamento de produtos
- Carrinho de compras
- Checkout com transações
- Histórico de pedidos

## 🚀 Próximas Melhorias (Opcional)

1. **Pagamento Online** - Integrar com Stripe ou PagSeguro
2. **Email** - Enviar confirmação de pedido por email
3. **API REST** - Criar API para mobile app
4. **Cache** - Melhorar performance com Redis
5. **Upload de Imagens** - Sistema de upload para produtos
6. **Avaliações** - Clientes avaliarem produtos
7. **Cupons de Desconto** - Sistema de cupons
8. **Relatórios** - Gráficos e estatísticas

---

**Seu e-commerce de joias está pronto! 💎**

Boa sorte com o projeto! 🚀
