# Tableau Calculated Fields

## Customer Value Band
```tableau
IF [Total Spend] >= 40000 THEN "High Value"
ELSEIF [Total Spend] >= 15000 THEN "Medium Value"
ELSE "Low Value"
END
```

## Spend per Order
```tableau
SUM([Total Spend]) / SUM([Orders])
```

## Customer Count
```tableau
COUNTD([Customer ID])
```
