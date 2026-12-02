# UniversityApp — Çoxqatlı Arxitektura (Tapşırıq 1)

C# (.NET Framework 4.8) və ADO.NET istifadə edilərək hazırlanmış çoxqatlı (N-Tier) tələbə qiymət idarəetmə sistemi.

## Layihə Strukturu
* **UniversityApp.Entities** — Verilənlər bazası modelləri (`Student`, `Course`, `Grade`)
* **UniversityApp.DataAccess** — SQL Server bağlantısı (`Db`) və Repository sinifləri (`IGradeRepository`, `GradeRepository`, `LookupRepository`)
* **UniversityApp.Business** — İş qaydaları (`GradeService`) və xüsusi xəta idarəetməsi (`BusinessException`)
* **UniversityApp.UI** — Windows Forms istifadəçi interfeysi (`Form1`, `App.config`)
* **Database/UniversityDB.sql** — SQL Server verilənlər bazası skripti

## Quraşdırma
1. `Database/UniversityDB.sql` faylını SQL Server Management Studio (SSMS)-də icra edin.
2. `UniversityApp.sln` faylını Visual Studio-da açın.
3. `UniversityApp.UI/App.config` daxilindəki `connectionString` sətrini öz SQL Server adınıza uyğunlaşdırın.
4. `UniversityApp.UI` layihəsini **Startup Project** təyin edib proqramı başladın (`F5`).
