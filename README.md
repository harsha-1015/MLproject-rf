## Wind Power Prediction & Optimal Location (Using Random Forest)
1. Wind Power Prediction (Random Forest)

The system uses a Random Forest Regression model to predict the wind power output based on key environmental conditions.
The model is trained using historical weather data from daily_weather_data.csv.

Input Features

Temperature (tavg)

Pressure (pres)

Wind Speed (wspd)

Number of Windmills (windmills)

How Random Forest Works

Random Forest builds multiple decision trees during training.
Each tree predicts wind power independently, and the final output is the average of all tree predictions, making the result more accurate and stable.

Prediction Function
def predict_wind_power(temp, pressure, wind_speed, windmills):
    input_df = pd.DataFrame([{
        'tavg': temp,
        'pres': pressure,
        'wspd': wind_speed,
        'windmills': int(windmills)
    }])
    return round(model.predict(input_df)[0], 2)

What It Does

Takes the user inputs

Converts them into a format understood by the model

Random Forest predicts the expected wind power in MW

Returns the final prediction

2. Finding the Optimal Location (Within 50 km Radius)

The system also identifies the best possible location near the user-provided coordinates to install windmills, based on predicted power output.

How It Works

The user selects a location (latitude and longitude)

The system searches all weather data points within a 50 km radius

For each nearby point:

It calculates distance using the Geodesic algorithm

It predicts power at that location using the Random Forest model

The location with the highest predicted power is selected as the optimal point

Distance Check & Power Evaluation
dist = geodesic((lat, lon), (row['Latitude'], row['Longitude'])).kilometers

if dist <= 50:
    power = predict_wind_power(row['tavg'], row['pres'], row['wspd'], windmills)

Output

The function returns the best location with:

Latitude & Longitude

Temperature

Wind Speed

Pressure

Predicted Power Output (MW)

## Summary

Random Forest is used to predict wind power based on environmental factors.

Geodesic distance is used to find weather points within a 50 km radius.

The system evaluates each nearby point and selects the optimal location that gives the maximum predicted wind energy.

This approach ensures reliable predictions and helps identify the most energy-efficient site for installing wind turbines.