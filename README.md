# FP_RGR

<p align="center"><b>МОНУ НТУУ КПІ ім. Ігоря Сікорського ФПМ СПіСКС</b></p>
<p align="center">
<b>Звіт з розрахунково-графічної роботи</b>
<br/><br/>
з дисципліни <br/> "Вступ до функціонального програмування"
</p>

<p align="right"><b>Студент:  Валентьєв В.В. КВ-21
<p align="right"><b>Рік: 2025 (дод. сесія)

## Завдання на розрахунково-графічну роботу

1. Реалізувати програму для обчислення функції згідно варіанту мовою Common Lisp. Варіант обирається згідно списку варіантів для лабораторних робіт за модулем 16: 1 -> 1, 2 -> 2, ..., 17 -> 1, 18 -> 2 і т.д.
2. Виконати тестування реалізованої програми.
3. Порівняти результати роботи програми мовою Common Lisp с розрахунками іншими засобами.

## Завдання за варіантом №2

<img width="543" height="146" alt="image" src="https://github.com/user-attachments/assets/73e8ea61-4de0-40f9-949a-f3f97fff3be9" />

## Реалізації обчислення функції мовою Common Lisp
```lisp
(defun calculate-sequence ()
  (labels ((iter (i prev acc) 
             (if (> i 30)
                 (nreverse acc)
                 (let ((curr (cond
                               ((= i 1) 1.0d0)
                               ((<= i 15) (+ (* prev 2.0d0) (* 5.0d0 (sin (float i 1.0d0)))))
                               ((= i 16) 2.0d0)
                               (t (+ (/ prev 2.0d0) (* 5.0d0 (cos (float i 1.0d0))))))))
                   (iter (1+ i) curr (cons (cons i curr) acc))))))
    (iter 1 0.0d0 '())))
```
## Функції виводу та запуску програми
```lisp
(defun print-results (data)
  (when data
    (let ((pair (car data)))
      (format t "~2d | ~14,6f~%" (car pair) (cdr pair)))
    (print-results (cdr data))))

(defun run ()
  (format t "~% i |        F(i)~%---|------------------~%")
  (print-results (calculate-sequence))
  (values))

(run)
```
## Результати роботи програми

<img width="314" height="771" alt="image" src="https://github.com/user-attachments/assets/cd2f16d3-feac-4fa2-b927-b3bd85200bda" />
<img width="1280" height="778" alt="image" src="https://github.com/user-attachments/assets/a5e0b3d3-cb67-483f-8b77-69f0d9e22854" />
<img width="1280" height="755" alt="image" src="https://github.com/user-attachments/assets/b1497e65-3819-47e0-abfe-16c19cc104f3" />





