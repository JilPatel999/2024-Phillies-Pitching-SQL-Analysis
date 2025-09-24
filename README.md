# ⚾ Phillies 2024 Pitching SQL Analysis

This mini-project explores the **2024 Philadelphia Phillies pitching performance** using SQL queries. The data was sourced from:  

- [Baseball Savant Statcast Search](https://baseballsavant.mlb.com/statcast_search) – advanced pitch-by-pitch tracking  
- [Baseball Reference](https://www.baseball-reference.com/teams/PHI/2024.shtml) – standard team pitching stats  

The raw data was **cleaned and pre-processed in Excel** before being imported into **SQL Workbench**, where exploratory and analytical queries were performed.  

---

## 📊 Objectives  
The project focuses on answering key questions such as:  
- Average pitches per at-bat overall, home vs away, and by batter handedness  
- Pitch usage frequency (by sequence, pitcher type, and game situation)  
- Home run analysis by pitch type and location  
- Identifying most common last pitches (fastball vs offspeed)  
- Zack Wheeler performance spotlight (release speed, spin rate, strikeouts, zones)  

---

## 🛠️ Tech Stack  
- **SQL Workbench** – query execution  
- **Excel** – data cleaning and formatting for SQL import  
- **Baseball Savant / Baseball Reference** – data sources  

---

## 🔑 Sample Queries  

### Average Pitches per At-Bat  
```sql
select AVG(pitch_number) as AvgNumofPitchesPerAtBat
from PhilliesPitching.phillieslastpitch;
```

### Home vs Away Comparison  
```sql
select 
  'Home' as TypeofGame, AVG(pitch_number) as AvgNumofPitchesPerAtBat
from PhilliesPitching.phillieslastpitch
where home_team = 'PHI'
union
select
  'Away' as TypeofGame, AVG(pitch_number) as AvgNumofPitchesPerAtBat
from PhilliesPitching.phillieslastpitch
where away_team = 'PHI';
```

### Top 5 HR Zones by Pitch  
```sql
select
  pitch_name,
  zone,
  count(*) as HR_Amount
from PhilliesPitching.phillieslastpitch
where events = 'home_run'
group by pitch_name, zone
order by HR_Amount desc
limit 5;
```

*(See the **Full SQL** section below for everything.)*  

---

## 🧾 Key Insights 
- Phillies pitchers averaged 3.8 pitches per at-bat (with slight differences home vs away).  
- Fastballs dominated last-pitch frequency, though offspeed pitches had notable usage in relief situations.  
- Zack Wheeler’s splitter produced the lowest average launch speed at 45.9 mph and surrendered just one home run in 2024, underscoring its effectiveness. 
- Relievers leaned on the 4-seam fastball, while starters favored the sinker.
- Specific pitch zone combos like 4-seam fastballs in zone 5 were linked to more home runs, highlighting areas for adjustment  


---

## 🚀 Future Work  
- Expand to **multi-year Phillies pitching trends**  
- Compare **starting vs bullpen effectiveness** across MLB teams  
- Visualization with Tableau or Python (matplotlib)  

---

## 🧠 About / Repo Description 
SQL-based analysis of the 2024 Philadelphia Phillies pitching staff. Data sourced from Baseball Savant and Baseball Reference, cleaned in Excel, and explored with SQL Workbench queries to uncover trends in pitch usage, at-bat outcomes, and player performance.

---

## 📜 Full SQL (as used in the project)

```sql
-- Finding Avg Pitches Per at Bat

select AVG(pitch_number) as AvgNumofPitchesPerAtBat
from PhilliesPitching.phillieslastpitch;


-- AVG Pitches Per at Bat Home vs Away

select 
	'Home' as TypeofGame, AVG(pitch_number) as AvgNumofPitchesPerAtBat
from PhilliesPitching.phillieslastpitch
where home_team = 'PHI'
union
select
	'Away' TypeofGaame,
    AVG(pitch_number) as AvgNumofPitchesPerAtBat
from PhilliesPitching.phillieslastpitch
where away_team = 'PHI';


-- AVG Pitches Per at Bat Lefty vs Righty
select 
	AVG(case when batter_position = 'L' then 1.00 * pitch_number end) as LeftyatBats,
    AVG(case when batter_position = 'R' then 1.00 * pitch_number end) as RightyatBats
from PhilliesPitching.phillieslastpitch;

-- AVG Pitches Per at Bat Lefty vs Righty Pitcher | Each Away Team
select distinct 
	home_team,
    pitcher_position,
    avg(1 * pitch_number) over (partition by home_team, pitcher_position)
from PhilliesPitching.phillieslastpitch
where away_team = 'PHI';


-- Top 3 Most Common Pitch For at Bat 1 through 10, and Total Amounts
with totalpitchsequence as (
	select distinct
		pitch_name,
		pitch_number,
		count(pitch_name) over (partition by pitch_name, pitch_number) as PitchFrequency
	from PhilliesPitching.phillieslastpitch
	where pitch_number < 11
),
PitchFrequencyRankQuery as (
	select *,
		rank() over (partition by pitch_number order by PitchFrequency desc) PitchFrequencyRanking
	from totalpitchsequence
)

select *
from PitchFrequencyRankQuery
where PitchFrequencyRanking < 4;


-- AVG Pitches Per at Bat Per Pitcher with 20+ Innings 

select distinct
	player_name, avg(pitch_number) as avg_pitch
from PhilliesPitching.phillieslastpitch PLP
join PhilliesPitching.philliespitchingstats PPS 
  ON PPS.pitcher = PLP.pitcher
where PPS.IP >= 20
group by player_name
order by avg_pitch desc;



-- Count of the Last Pitches Thrown
select pitch_name, count(*) as TimesThrown
from PhilliesPitching.phillieslastpitch
group by pitch_name
order by count(*) desc;

-- Count of the Different Last Pitches Fastball or Offspeed 
select 
	sum(case when pitch_name in ('4-Seam Fastball', 'Cutter') then 1 else 0 end) as Fastball,
	sum(case when pitch_name not in ('4-Seam Fastball', 'Cutter') then 1 else 0 end) as Offspeed
from PhilliesPitching.phillieslastpitch;

-- Percentage of the Different Last Pitches Fastball or Offspeed
select 
	100 * sum(case when pitch_name in ('4-Seam Fastball', 'Cutter') then 1 else 0 end) / count(*) as Fastball,
	100 * sum(case when pitch_name not in ('4-Seam Fastball', 'Cutter') then 1 else 0 end) / count(*) as Offspeed
from PhilliesPitching.phillieslastpitch;


-- Top 5 Most Common Last Pitch For a Relief Pitcher vs Starting Pitcher 
select *
from (
	select 
		a.pos,
		a.pitch_name,
		a.TimesThrown,
		rank() over (partition by a.pos order by a.TimesThrown desc) PitchRank
	from (
		select PPS.pos, PLP.pitch_name, count(*) TimesThrown
		from PhilliesPitching.phillieslastpitch PLP
		join PhilliesPitching.philliespitchingstats PPS on PPS.pitcher = PLP.pitcher
		group by PPS.pos, PLP.pitch_name
	) a
)b
where b.PitchRank < 6;

--                      Home Run Analysis 

--  Finding HRs given up by zone and pitch, showing the top 5
select
	pitch_name,
    zone,
    count(*) as HR_Amount
from PhilliesPitching.phillieslastpitch
where events = 'home_run'
group by pitch_name, zone
order by HR_Amount desc
limit 5;


-- 										Zack Wheeler Focus
-- AVG Release Speed, Spin Rate, strikeouts, and Most Popular Zone
select 
	avg(release_speed) as Avg_Release_Speed,
    avg(release_spin_rate) as Avg_spin_rate,
    sum(case when events = 'strikeout' then 1 else 0 end) as strikeouts,
    max(zones.zone) as Zone
from PhilliesPitching.phillieslastpitch PLP
join(
	select top 1 pitcher, zone, count(*) as zonenum
    from PhilliesPitching.phillieslastpitch PLP
	where player_name = 'Wheeler, Zack'
    group by pitcher, zone
    order by count(*) desc
) zones on zones.pitcher = PLP.pitcher
where player_name = 'Wheeler, Zack'

-- Top Pitches for each infield position where total pitches are over 5
select *
from (
	select pitch_name, count(*) as timeshift, 'Third' as Position
	from PhilliesPitching.phillieslastpitch
	where hit_location = 5 and player_name = 'Wheeler, Zack'
	group by pitch_name
	union
	select pitch_name, count(*) as timeshift, 'Short' as Position
	from PhilliesPitching.phillieslastpitch
	where hit_location = 6 and player_name = 'Wheeler, Zack'
	group by pitch_name
	union
	select pitch_name, count(*) as timeshift, 'Second' as Position
	from PhilliesPitching.phillieslastpitch
	where hit_location = 4 and player_name = 'Wheeler, Zack'
	group by pitch_name
	union
	select pitch_name, count(*) as timeshift, 'First' as Position
	from PhilliesPitching.phillieslastpitch
	where hit_location = 3 and player_name = 'Wheeler, Zack'
	group by pitch_name
) as a
where timeshift > 4
order by timeshift desc;

-- Different Balls/Strikes with Frequency When Someone is On Base
select balls, strikes, count(*) as frequency
from PhilliesPitching.phillieslastpitch
where (on_3b is not null or on_2b is not null or on_1b is not null) and player_name = 'Wheeler, Zack'
group by balls, strikes
order by frequency;

-- Which Pitch Caused the Lowest Launch Speed
select
	pitch_name, 
    avg(launch_speed * 1.00) as launch_speed_avg
from PhilliesPitching.phillieslastpitch
where player_name = 'Wheeler, Zack'
group by pitch_name
order by launch_speed_avg
limit 1;
```
