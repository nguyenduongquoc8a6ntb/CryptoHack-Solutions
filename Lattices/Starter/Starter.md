# $\textsf{\color{crimson}L\color{darkorange}A\color{goldenrod}T\color{green}T\color{teal}I\color{royalblue}C\color{darkorchid}E\color{crimson}S \color{darkorange}(\color{goldenrod}S\color{green}t\color{teal}a\color{royalblue}r\color{darkorchid}t\color{crimson}e\color{darkorange}r\color{goldenrod}) \color{green}- \color{teal}C\color{royalblue}r\color{darkorchid}y\color{crimson}p\color{darkorange}t\color{goldenrod}o\color{green}H\color{teal}a\color{royalblue}c\color{darkorchid}k}$

## Vectors
### 1. Description
<table>
<tr>
<td>

Time for the flag! Given a three dimensional vector space defined over the reals, where ${\color{darkorange}v = (2, 6, 3)}$, ${\color{green}w = (1, 0, 0)}$ and ${\color{teal}u = (7, 7, 2)}$, calculate ${\color{crimson}3 \cdot (2 \cdot v - w) \cdot 2 \cdot u}$.

</td>
</tr>
</table>

### 2. Mathematical Background & Solution
- Ta có $\vec{a} = (x_a,y_a)$ và $\vec{b} = (x_b,y_b)$ khi đó ta có phép **cộng** và **nhân vô hướng** như sau:

  > - Cộng 2 vector: $\vec{a} + \vec{b} = (x_a + x_b, y_a + y_b)$
  > - Nhân vô hướng 2 vector: $\vec{a} . \vec{b} = x_a . x_b + y_a . y_b$
- Bài cho ta ba vector $\vec{v} = (2,6,3)$, $\vec{w} = (1,0,0)$ và $\vec{u} = (7,7,2)$. Khi đó ta dễ dàng tính được:
  - $3 . (2 . \vec{v} - \vec{w}) . 2 . \vec{u} = 702$
- Vậy $flag$ là **702**.
  
## Size and Basis
### 1. Description
<table>
<tr>
<td>

That's a lot of stuff, but we'll be needing it. Time for the flag. Given the vector ${\color{darkorange}v = (4, 6, 2, 5)}$, calculate its size.

</td>
</tr>
</table>

### 2. Mathematical Background & Solution
- Công thức tính kích thước của 1 vector $\vec{v} = (a,b,c,d,e,...) \iff \left| \vec{v} \right| = \sqrt{a^2 + b^2 + c^2 + d^2 + e^2 + ...})$
- Áp dụng vô bài này ta dễ dàng tính được: $\vec{v} = (4,6,2,5) \iff \left| \vec{v} \right| = \sqrt{4^2 + 6^2 + 2^2 + 5^2} = 9$.
- Vậy $flag$ là **9**.

## Gram Schmidt
### 1. Description
<table>
<tr>
<td>

To test your code, let's grab the flag. Given the following basis vectors:

<div align="center">

${\color{darkorange}v_1 = (4, 1, 3, -1)}, \quad {\color{green}v_2 = (2, 1, -3, 4)}, \quad {\color{teal}v_3 = (1, 0, -2, 7)}, \quad {\color{darkorchid}v_4 = (6, 2, 9, -5)}$

</div>

use the **Gram-Schmidt** algorithm to calculate an orthogonal basis. The flag is the float value of the **second component** of ${\color{crimson}u_4}$ to **5 significant figures**.

</td>
</tr>
</table>

### 2. Mathematical Background & Solution
- Thuật toán **Gram-Schmidt** là một thuật toán biến một bộ vector xiên thành một bộ các vector vuông góc nhau. Cách làm tổng quát là giữ vector đầu xong


