```python
import pandas as pd

# Load the dataset 
file_path = "C:/Users/Nimish/Downloads/st perterburg info.xlsx"
df = pd.read_excel(file_path)
print(df.head(10))
```


```python
# Convert necessary columns to numeric
df["SQMETERS"] = pd.to_numeric(df["SQMETERS"], errors="coerce")
df["BuildValue"] = pd.to_numeric(df["BuildValue"], errors="coerce")
```


```python
#clean data
df["Impact_I_2030"] = df["Impact_I_2030"].str.strip()
df["Impact_I_ 2050"] = df["Impact_I_ 2050"].str.strip()
df["Impact_I_ 2090"] = df["Impact_I_ 2090"].str.strip()
df["Impact_IH_ 2090"] = df["Impact_IH_ 2090"].str.strip()
df["Impact_IH_2050"] = df["Impact_IH_2050"].str.strip()
df["Impact_IH_2030"] = df["Impact_IH_2030"].str.strip()
```


```python
# 1) % of total area inundated for intermediate scenario for direct impact
total_area = df["SQMETERS"].sum()
direct_impact_area_2030 = df[df["Impact_I_2030"].isin(["Direct", "Direct & Indirect"])]["SQMETERS"].sum()
direct_impact_percentage_2030 = (direct_impact_area_2030 / total_area) * 100

direct_impact_area_2050 = df[df["Impact_I_ 2050"].isin(["Direct", "Direct & Indirect"])]["SQMETERS"].sum()
direct_impact_percentage_2050 = (direct_impact_area_2050 / total_area) * 100

direct_impact_area_2090 = df[df["Impact_I_ 2090"].isin(["Direct", "Direct & Indirect"])]["SQMETERS"].sum()
direct_impact_percentage_2090 = (direct_impact_area_2090 / total_area) * 100
```


```python
# 2) % of total area inundated for intermediate scenario for indirect impact
total_area = df["SQMETERS"].sum()
indirect_impact_area_2030= df[df["Impact_I_2030"] == "Direct & Indirect"]["SQMETERS"].sum()
indirect_impact_percentage_2030 = (indirect_impact_area_2030 / total_area) * 100

indirect_impact_area_2050 = df[df["Impact_I_ 2050"] == "Direct & Indirect"]["SQMETERS"].sum()
indirect_impact_percentage_2050 = (indirect_impact_area_2050 / total_area) * 100

indirect_impact_area_2090 = df[df["Impact_I_ 2090"] == "Direct & Indirect"]["SQMETERS"].sum()
indirect_impact_percentage_2090 = (indirect_impact_area_2090 / total_area) * 100
```


```python
# 3) % of total area inundated for intermediate high scenario for direct impact
total_area = df["SQMETERS"].sum()
direct_impact_area_2030_IH = df[df["Impact_IH_2030"].isin(["Direct", "Direct & Indirect"])]["SQMETERS"].sum()
direct_impact_percentage_2030_IH = (direct_impact_area_2030_IH / total_area) * 100

direct_impact_area_2050_IH = df[df["Impact_IH_2050"].isin(["Direct", "Direct & Indirect"])]["SQMETERS"].sum()
direct_impact_percentage_2050_IH = (direct_impact_area_2050_IH / total_area) * 100

direct_impact_area_2090_IH = df[df["Impact_IH_ 2090"].isin(["Direct", "Direct & Indirect"])]["SQMETERS"].sum()
direct_impact_percentage_2090_IH = (direct_impact_area_2090_IH / total_area) * 100
```


```python
# 4) % of total area inundated for intermediate high scenario for Indirect impact
total_area = df["SQMETERS"].sum()
indirect_impact_area_2030_IH = df[df["Impact_IH_2030"] == "Direct & Indirect"]["SQMETERS"].sum()
indirect_impact_percentage_2030_IH = (indirect_impact_area_2030_IH / total_area) * 100

indirect_impact_area_2050_IH = df[df["Impact_IH_2050"] == "Direct & Indirect"]["SQMETERS"].sum()
indirect_impact_percentage_2050_IH = (indirect_impact_area_2050_IH / total_area) * 100

indirect_impact_area_2090_IH = df[df["Impact_IH_ 2090"] == "Direct & Indirect"]["SQMETERS"].sum()
indirect_impact_percentage_2090_IH = (indirect_impact_area_2090_IH / total_area) * 100
```


```python
# 5) Building value with respect to building categories (OCC_CLS)
building_value_by_category = df.groupby("OCC_CLS")["BuildValue"].sum()
```


```python
# 6) Building vulnerability in % for OCC_CLS
total_buildings = len(df)
building_vulnerability = df.groupby("OCC_CLS")["bldg_Vuln"].count()
building_vulnerability_percentage = (building_vulnerability / total_buildings) * 100
```


```python
# Print results
print(f"1) % of total area inundated intermediate (Direct Impact): {direct_impact_percentage_2030:.2f}%")
print(f"1) % of total area inundated intermediate (Direct Impact): {direct_impact_percentage_2050:.2f}%")
print(f"1) % of total area inundated intermediate (Direct Impact): {direct_impact_percentage_2090:.2f}%")
print(f"2) % of total area inundated intermediate (Indirect Impact): {indirect_impact_percentage_2030:.2f}%")
print(f"2) % of total area inundated intermediate (Indirect Impact): {indirect_impact_percentage_2050:.2f}%")
print(f"2) % of total area inundated intermediate (Indirect Impact): {indirect_impact_percentage_2090:.2f}%")

print(f"1) % of total area inundated intermediate high (Direct Impact): {direct_impact_percentage_2030_IH:.2f}%")
print(f"1) % of total area inundated intermediate  high(Direct Impact): {direct_impact_percentage_2050_IH:.2f}%")
print(f"1) % of total area inundated intermediate  high(Direct Impact): {direct_impact_percentage_2090_IH:.2f}%")
print(f"2) % of total area inundated intermediate  high(Indirect Impact): {indirect_impact_percentage_2030_IH:.2f}%")
print(f"2) % of total area inundated intermediate  high(Indirect Impact): {indirect_impact_percentage_2050_IH:.2f}%")
print(f"2) % of total area inundated intermediate  high(Indirect Impact): {indirect_impact_percentage_2090_IH:.2f}%")


print("\n3) Building Value by Category:\n", building_value_by_category)
print("\n4) Building Vulnerability % by Category:\n", building_vulnerability_percentage)
```

    1) % of total area inundated intermediate (Direct Impact): 1.12%
    1) % of total area inundated intermediate (Direct Impact): 1.84%
    1) % of total area inundated intermediate (Direct Impact): 8.92%
    2) % of total area inundated intermediate (Indirect Impact): 0.57%
    2) % of total area inundated intermediate (Indirect Impact): 0.71%
    2) % of total area inundated intermediate (Indirect Impact): 4.35%
    1) % of total area inundated intermediate high (Direct Impact): 1.14%
    1) % of total area inundated intermediate  high(Direct Impact): 2.26%
    1) % of total area inundated intermediate  high(Direct Impact): 16.87%
    2) % of total area inundated intermediate  high(Indirect Impact): 0.58%
    2) % of total area inundated intermediate  high(Indirect Impact): 0.80%
    2) % of total area inundated intermediate  high(Indirect Impact): 10.30%
    
    3) Building Value by Category:
     OCC_CLS
                        0.000000e+00
    Agriculture         8.080957e+07
    Assembly            5.128762e+09
    Commercial          2.950672e+10
    Education           7.328751e+09
    Government          5.299422e+09
    Industrial          9.868657e+09
    Residential         9.854386e+10
    Unclassified        1.598440e+10
    Utility and Misc    3.620420e+09
    Name: BuildValue, dtype: float64
    
    4) Building Vulnerability % by Category:
     OCC_CLS
                         0.000245
    Agriculture          0.034570
    Assembly             0.761770
    Commercial           3.458734
    Education            0.646536
    Government           0.506049
    Industrial           1.034408
    Residential         76.841904
    Unclassified         0.908632
    Utility and Misc     0.407977
    Name: bldg_Vuln, dtype: float64
    
