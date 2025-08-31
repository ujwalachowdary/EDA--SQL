select \*

from layoffs\_staging2;

**-- looking into the maximum of both columns**



select MAX(total\_laid\_off),MAX(percentage\_laid\_off)

from layoffs\_staging2;

-- Which companies had 1 which is basically 100 percent of they company laid off

select \*

from layoffs\_staging2

where percentage\_laid\_off = 1

ORDER BY total\_laid\_off DESC;



**-- lets see  funds\_raised\_millions in order by see we can easily know which company got  lot of funnds**

select \*

from layoffs\_staging2

where percentage\_laid\_off = 1

ORDER BY funds\_raised\_millions DESC;



**-- lets  take  a look at sum of total\_laid\_off**

select company, sum(total\_laid\_off)

from layoffs\_staging2

group by company

order by 2 desc;



**-- we can check the max and min of the dates in the layoff  data set**

 select max(`date`) ,min(`date`)

from layoffs\_staging2;



**-- it shows which industry has most layoffs**



select industry, sum(total\_laid\_off)

from layoffs\_staging2

group by industry

order by 2 desc;



**-- we can look for individual years**



select YEAR(`date`), sum(total\_laid\_off)

from layoffs\_staging2

group by YEAR(`date`)

order by 2 desc;



select substring(`date`,1,7) as `month` ,sum(total\_laid\_off)

from layoffs\_staging2

WHERE substring(`date`,1,7) is  not null

group by `month`

order by  1 ASC;



**-- Rolling Total of Layoffs Per Month using cte**



with rolling\_total as

(

select substring(`date`,1,7) as `month` ,sum(total\_laid\_off) as total\_off

from layoffs\_staging2

WHERE substring(`date`,1,7) is  not null

group by `month`

order by  1 ASC

)

select `month`,total\_off

,sum(total\_off) over(order by `month`) as Rolling\_total

from rolling\_total;



select company,year(`date`), sum(total\_laid\_off)

from layoffs\_staging2

group by  company,year(`date`)

order by 3 desc;

 

**-- Earlier we looked at Companies with the most Layoffs. Now let's look at that per year.**



with company\_year(company,years,total\_laid\_off) as

(

select company,year(`date`), sum(total\_laid\_off)

from layoffs\_staging2

group by  company,year(`date`)

order by 3 desc

)

select \*,

DENSE\_RANK() OVER( partition by years ORDER BY total\_laid\_off desc  ) AS RANKING

from company\_year

WHERE years is not null

order by RANKING asc;



**-- we can use multiple ctes in the same query**

 

 with company\_year(company,years,total\_laid\_off) as

(

select company,year(`date`), sum(total\_laid\_off)

from layoffs\_staging2

group by  company,year(`date`)

order by 3 desc

)

,company\_year\_rank as (

    select \*,

    DENSE\_RANK() OVER( partition by years ORDER BY total\_laid\_off desc ) AS RANKING

    from company\_year

    WHERE years is not null

    order by RANKING asc

)

select \*

from company\_year\_rank

where RANKING <=5;



 



**-- Companies with the biggest single Layoff**



 select company,max(total\_laid\_off)

from layoffs\_staging2

group by company

order by 2 desc

limit 5;

 

**-- Companies with the most Total Layoffs**



 select company,sum(total\_laid\_off) as most\_layoff

from layoffs\_staging2

group by company

order by 2 desc

limit 5;

 

 

