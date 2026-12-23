# Appointment No-Show Analysis
 
Why do patients miss medical appointments? This project analyses 110,521 appointments (29 April to 8 June 2016) from the Kaggle medical appointment no-show dataset, using MySQL and Power BI.
 
![Dashboard](<img width="1102" height="617" alt="image" src="https://github.com/user-attachments/assets/3676130c-4a5b-4ddf-b9cb-12803329ea69" />
)
 
## Key findings
- 20.19% of appointments were missed.
- Lead time matters most among the factors charted: about 5% of same-day bookings are missed, against about 32% of bookings made 8 or more days ahead.
- Rule-based risk tiers separate outcomes: High 31.3%, Medium 21.7%, New Patient 19.2%, Low 8.7%.
 
## Risk tier rules
| Tier | Rule (applied in this order) |
|---|---|
| New Patient - Monitor | No prior appointments |
| High | Prior no-show rate at least 50%, or lead time 8+ days |
| Medium | Prior no-show rate at least 20%, or lead time 4-7 days |
| Low | Everything else |
 
## Repository
- `data/`: cleaned appointments and the exported risk view
- `sql/`: cleaning, exploration and risk view queries
- `dashboard/`: Power BI template and screenshot
 
## Opening the dashboard
Open the `.pbit` file in Power BI Desktop. It expects the CSVs in `C:\Users\Admin\Downloads`, so change the source path under Transform data to your copy of `data/`.
 
## Limitations
- Patient history can include other appointments from the same day, in no fixed order.
- New patients are not scored by lead time.
- Saturday has only 39 appointments, so its rate is not comparable with weekdays.
- Tier thresholds are judgement-based and not tested on a later period.
- This is a historical analysis; it does not show cause.
