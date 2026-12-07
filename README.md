# შრომის ბაზრის ანალიზი

SMART Support-ის ანალიტიკური ანგარიში დამსაქმებლებისთვის.

- მიმდინარე ანგარიში: https://swork-gif.github.io/Market-Analysis/
- ოქტომბერი 2026: https://swork-gif.github.io/Market-Analysis/2026-10/

ყოველი თვის ანგარიში ცალკე საქაღალდეშია (`2026-10/`, `2026-11/` …). მთავარ გვერდზე (`index.html`) ყოველთვის ბოლო თვეა.

WordPress-ში ჩასასმელი კოდი: `embed/wordpress.html`.

## შენი გზა შრომის ბაზარზე (სამუშაოს მაძიებლისთვის)

- რეპორტი: https://swork-gif.github.io/Market-Analysis/shenigza/
- WordPress-ში ჩასასმელი კოდი: `embed/shenigza-wordpress.html`

## ვაკანსიების მიმოხილვა (თვის ანალიზი, სამუშაოს მაძიებლისთვის)

- რეპორტი: https://swork-gif.github.io/Market-Analysis/puls/ (ყველა თვე, თვის გადამრთველით)
- კონკრეტული თვე: `…/puls/#2026-11`, `…/puls/#2026-10` (ამ დროს გადამრთველი დამალულია)
- WordPress-ში ჩასასმელი კოდი: `embed/puls-wordpress.html`

## ანალიზი მიმართულების მიხედვით (კვირის რეპორტები)

- HR: https://swork-gif.github.io/Market-Analysis/mimartulebebi/hr/
  წყარო: artifact „პროფესიების მიმოხილვა“ (https://claude.ai/artifact/G9ZULcBv31r9fwMZJoVjvV), index.html ზუსტად ისე კოპირდება.
- საიტის განახლება: artifact-ის index.html დააკოპირე mimartulebebi/hr/index.html-ში, commit, push main-ზე.
  ბოლოში არსებული სკრიპტი ({smartPathHeight}) უნდა დარჩეს, რომ საიტზე ჩარჩომ სიმაღლე თავად აიღოს.
- WordPress ჩასასმელი კოდი: embed/puls-wordpress.html (მისამართი შეცვალე .../mimartulebebi/hr/-ით).

## თვეების შედარება (ვაკანსიები და საშუალო ხელფასი)

- გვერდი: https://swork-gif.github.io/Market-Analysis/shedareba/
- მონაცემები: `shedareba/data.json`. ახალი თვის დამატებისას შეავსე `n` (ვაკანსიები) და `sal` (საშუალო ხელფასი, ₾); გრაფიკი და ცხრილი თავად განახლდება.
- WordPress-ში ჩასასმელი კოდი: `embed/shedareba-wordpress.html` (შრომის ბაზრის ანალიზის გვერდზე, თვის ჩანართების ზემოთ).
