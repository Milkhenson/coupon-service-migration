# C4 Level 1 - System Context

Диаграмма C4 Level 1 (System Context) для сервиса купонов. Нотация: PlantUML C4.

![C4 L1 - System Context](images/c4-l1.png)

## Исходный код диаграммы (PlantUML C4)

```text
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

title C4 L1 - System Context: Сервис купонов

System(coupon, "Сервис купонов", "Активация, проверка, гашение, восстановление, ключи касс, массовые операции")

System_Ext(pos, "Касса (POS)", "Внешняя система: активация, проверка, гашение, восстановление, проверка/выдача ключа")
System_Ext(promo, "Система акций", "Внешний источник акций, ТТ, дат действия")
System_Ext(dwh, "DWH компании", "Внешний получатель купонов и событий")

Rel(pos, coupon, "Активация, проверка, гашение, восстановление, проверка/выдача ключа", "API, внутренний канал")
Rel(promo, coupon, "Акции, ТТ, даты", "ETL каждые 15 мин")
Rel(coupon, dwh, "Купоны и события", "Ежедневно + Kafka")

@endumla
