# LEGO Catalog

ქართული, responsive LEGO კატალოგი, რომელიც აგებულია მოწოდებული `LEGO (3).xlsm` ფაილის `ლეგო` ფურცლიდან.

## მონაცემები
- კატალოგში შეტანილია ყველა 1,549 პროდუქტის ჩანაწერი, რომელსაც აქვს Article ან Description of goods.
- ფასის ძირითად წყაროდ გამოყენებულია `Retail GEL`; თუ ეს ფასი არ არის, გამოიყენება `Online GEL`, შემდეგ `RRP GEL`.
- მარაგი მოდის `Quantity` სვეტიდან.
- CMR ფურცელი პროდუქციის კატალოგისთვის არ გამოყენებულა.

## გაშვება
`index.html` და `products.json` უნდა დარჩეს ერთ საქაღალდეში.

რეკომენდებულია ლოკალური სერვერი, რადგან ბრაუზერმა `products.json` უნდა წაიკითხოს:
1. გახსენი საქაღალდე VS Code-ში.
2. გაუშვი Live Server გაფართოებით `index.html`.
ან Python-ით:
```bash
python -m http.server 8000
```
შემდეგ გახსენი `http://localhost:8000`.

## GitHub Pages
ატვირთე `index.html`, `products.json` და `README.md` repository-ის root-ში. GitHub-ში Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## AI ფილტრი
ჭკვიანი ფილტრი ამ ვერსიაში მუშაობს ბრაუზერში წესებზე დაფუძნებული ქართული/ინგლისური მოთხოვნების ამოცნობით (ფასის ზღვარი, თემა, მარაგი და დახარისხება). ის არ უკავშირდება გარე AI API-ს.
