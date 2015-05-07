Welcome to the kezia-js wiki!
` for (var i = 0; i < dataArray.length; i++) {
                var data = dataArray[i];

                var dimension = data[dimensionInd];
                var series = data[seriesInd];

                seriesNameCollection[series] = series;

                // add the fact of the data to the fact stored in the cross table model
                var dimFacts = Common.valueOrDefault(this.model[dimension], {});
                var fact = Number(Common.valueOrDefault(dimFacts[series], 0)) + Number(data[factInd]);
                dimFacts[series] = fact;
                this.model[dimension] = dimFacts;

                // calculate the max value on the fly
                if (fact > this.maxValue) {
                    this.maxValue = fact;
                }
            }`