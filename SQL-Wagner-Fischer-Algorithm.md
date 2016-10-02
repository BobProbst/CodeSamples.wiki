	CREATE FUNCTION [dbo].[f_least_of_three]
		(@a AS INT, @b AS INT, @c AS INT)
	RETURNS INT
	AS
	BEGIN
		DECLARE @ret INT
		DECLARE @maxint INT = 2147483647

		SET @ret = CASE WHEN ISNULL(@a,@maxint) < ISNULL(@b,@maxint) THEN @a ELSE @b END


		SET @ret = CASE WHEN ISNULL(@c,@maxint) < ISNULL(@ret,@maxint) THEN @c ELSE @ret END

		RETURN @ret
	END
	GO

	CREATE FUNCTION dbo.f_Wagner_Fischer_Distance (
		@str1 as varchar(MAX),
		@str2 as varchar(max),
		@early_exit_threshhold INT --this lets us exit early if it looks like the outcome will be a greater distance than we care about
		
	) RETURNS int 
	AS BEGIN

		-- https://en.wikipedia.org/wiki/Wagner%E2%80%93Fischer_algorithm
		--related:
			--https://en.wikipedia.org/wiki/Edit_distance
			--https://en.wikipedia.org/wiki/Hamming_distance
			--https://en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance

		--slows down considerably with long strings

		DECLARE @ret INT = @early_exit_threshhold

		IF ABS(LEN(@str1)-LEN(@str2)) < @early_exit_threshhold
		begin

			--table for computing Wagner_Fischer_Distance
			DECLARE @WF_Dist TABLE (
				m INT,
				val_m CHAR(1),
				n INT,
				val_n CHAR(1),
				WF_dist int,
				dist_from_slope float	
			)

			DECLARE @i INT , @j INT

			--parse each char of first string into table M
			DECLARE @table_m TABLE (
				m INT identity(0,1) NOT null,
				val_m CHAR(1)
			)

			SET @i = 1

			INSERT INTO @table_m (val_m) VALUES(NULL)

			WHILE @i <= LEN(@str1) 
			BEGIN
				INSERT INTO @table_m (val_m) VALUES (SUBSTRING(@str1,@i,1))

				SET @i = @i+1

			end

			--parse each char of second string into table N
			DECLARE @table_n TABLE (
				n INT identity(0,1) NOT null,
				val_n CHAR(1)
			)

			SET @i = 1

			INSERT INTO @table_n (val_n) VALUES(NULL)

			WHILE @i <= LEN(@str2) 
			BEGIN
				INSERT INTO @table_n (val_n) VALUES (SUBSTRING(@str2,@i,1))

				SET @i = @i+1

			END

			--merge them and prepopulate the null string rows
			INSERT INTO @WF_Dist
					( m, val_m, n, val_n, WF_dist )
			SELECT m,val_m,n,val_n,
			WF_dist = CASE when val_m IS NULL THEN ISNULL(n,0) ELSE 
						CASE WHEN val_n IS NULL THEN ISNULL(m,0) ELSE NULL END 
					  END   
			--cartesian product - all permutations of each string
			FROM @table_m 
			, @table_n 

			--Run the algorithm
			------------------------------------------------
			DECLARE @m INT, 
					@n INT,
					@wf int

			DECLARE @max_m INT,	
					@max_n INT,
					@slope FLOAT,
					@dist_from_slope float	

			SELECT @max_m = MAX(m) FROM @WF_Dist
			SELECT @max_n = MAX(n) FROM @WF_Dist

			SET @slope = @max_m/CAST(@max_n AS NUMERIC)

			SET @m  = 1

			WHILE @m <= @max_m
			BEGIN
				SET @n = 1

				WHILE @n <= @max_n
				BEGIN
					SELECT @wf = 
							CASE
								--if string matches, take prior
								WHEN val_m = val_n THEN (SELECT TOP 1 WF_dist FROM @WF_Dist WHERE m = @m-1 AND n = @n-1)
								ELSE
									dbo.f_least_of_three( 
										--deletion
										(SELECT TOP 1 WF_dist + 1 FROM @WF_Dist WHERE m = @m-1 AND n = @n), 
										--insertion
										(SELECT TOP 1 WF_dist + 1 FROM @WF_Dist WHERE m = @m AND n = @n-1),
										--substitution
										(SELECT TOP 1 WF_dist + 1 FROM @WF_Dist WHERE m = @m-1 AND n = @n-1)
									)
							END,
							@dist_from_slope = abs(@m-(@n*@slope))
					 FROM @WF_Dist
					WHERE m = @m 
					  AND n = @n

					--this lets us exit early if it looks like the outcome will be a greater distance than we care about
					IF @wf >= @early_exit_threshhold AND @dist_from_slope < 1
						break

					UPDATE @WF_Dist
					   SET WF_dist = @wf,
					   dist_from_slope = @dist_from_slope
					 WHERE m = @m 
					   AND n = @n

					SET @n = @n +1

				END
			
				----this lets us exit early if it looks like the outcome will be a greater distance than we care about
				IF @wf >= @early_exit_threshhold AND @dist_from_slope < 1
					break

				SET @m = @m + 1
			END

			SET @ret =
				(SELECT TOP 1 WF_dist
				FROM    @WF_Dist
				WHERE   dist_from_slope = ( SELECT  MIN(dist_from_slope)
											FROM    @WF_Dist
											WHERE   m BETWEEN @m - 1 AND @m
										  )
						AND m BETWEEN @m - 1 AND @m) 

		end

		RETURN @ret		

	end
	GO
