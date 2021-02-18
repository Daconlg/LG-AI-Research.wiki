# Quality distribution
- Different models(firmware version) have different distributions of quality
![image](https://user-images.githubusercontent.com/17453822/108415695-35896600-7271-11eb-8a17-fa91c25136e3.png)

# The relationship between complaint and quality
- complaint data exists for each user
- to understand the relationship two data, quality data was grouped for each user
    - [user_id, fwver, quality1_mean, quality1_std, quality1_max … ] join [user_id, problem]

- created a single feature model for each quality column.
    - example
        - model 1 (fw 3.11.1167) [quality1_mean, problem]
        - model 2 (fw 3.11.1167) [quality1_std, problem]
        - model 3 (fw 3.11.1167) [quality2_mean, problem]
- each model is scored using cross_val_score(score=‘AUC’)
- a high score means it is a significant column
![image](https://user-images.githubusercontent.com/17453822/108416030-8b5e0e00-7271-11eb-9a7f-b468d45f2dae.png)


# Analysis of results 
- Some outliers have been removed for readability
![image](https://user-images.githubusercontent.com/17453822/108416159-ac266380-7271-11eb-9040-87ce6b731b89.png)
<br>

![image](https://user-images.githubusercontent.com/17453822/108416201-b9435280-7271-11eb-936c-49b8e12b9251.png)

**The same quality columns(10), but the meaning and distribution are different by fwver**
