# Домашнее задание к занятию "`SQL. Часть 2`" - `Котуков Евгений`
---

Задание можно выполнить как в любом IDE, так и в командной строке.

### Задание 1

Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:
- фамилия и имя сотрудника из этого магазина;
- город нахождения магазина;
- количество пользователей, закреплённых в этом магазине.

### Решение:

```
select
	s.first_name,
	s.last_name,
	ci.city,
	count(c.customer_id) customer_count
from store st
join staff s on st.store_id = s.store_id
join address a on st.address_id = a.address_id
join city ci on a.city_id = ci.city_id
join customer c on st.store_id = c.store_id
group by
	st.store_id,
	s.staff_id,
	s.first_name,
	s.last_name,
	ci.city
having count(c.customer_id) > 300;
```

Получен результат:
<img src = "img/12-041.png" width = 100%>

### Задание 2

Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

### Решение:

```
select count(*)
from film
where length > (select avg(length) from film);
```

Получен результат:
<img src = "img/12-042.png" width = 100%>

### Задание 3

Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.

### Решение:

```
select
	date_format(payment_date, '%Y-%m') payment_month,
	sum(amount) total_amount,
	count(rental_id) rental_count
from payment
group by date_format(payment_date, '%Y-%m')
order by total_amount desc
limit 1;
```

Получен результат:
<img src = "img/12-043.png" width = 100%>


## Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению, и никак не повлияют на получение вами зачёта по этому домашнему заданию. Вы можете их выполнить, если хотите глубже шире разобраться в материале.

### Задание 4*

Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку «Премия». Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе должно быть значение «Нет».

### Решение:

```
select
	s.staff_id,
	s.first_name,
	s.last_name,
	count(p.payment_id) sales_count,
	case
		when count(p.payment_id) > 8000 then 'Да'
		else 'нет'
	end bonus
from staff s
left join payment p on s.staff_id = p.staff_id
group by
	s.staff_id,
	s.first_name,
	s.last_name;

```

Получен результат:
<img src = "img/12-044.png" width = 100%>

### Задание 5*

Найдите фильмы, которые ни разу не брали в аренду.

### Решение:

```
select
	f.film_id,
	f.title
from film f
left join inventory i on f.film_id = i.film_id
left join rental r on i.inventory_id = r.inventory_id
where r.rental_id is null;
```

Получен результат:
<img src = "img/12-045.png" width = 100%>