map에서의 한 점의 index값 계산, 사이즈 계산, 경로에서의 cost계산 등을 담당하는 상위 class다.<br>
멤버로는
```c
    public:
         virtual bool calculatePotentials(unsigned char* costs, double start_x, double start_y, double end_x, double 
                                     end_y, int cycles, float* potential) = 0;

        /**
         * @brief  Sets or resets the size of the map
         * @param nx The x size of the map
         * @param ny The y size of the map
         */
        virtual void setSize(int nx, int ny);
        /**< sets or resets the size of the map */
        void setLethalCost(unsigned char lethal_cost);
        void setNeutralCost(unsigned char neutral_cost);
        void setFactor(float factor);
        void setHasUnknown(bool unknown);
        void clearEndpoint(unsigned char* costs, float* potential, int gx, int gy, int s);
    protected:
        inline int toIndex(int x, int y);
        int nx_, ny_, ns_; /**< size of grid, in pixels */
        bool unknown_;
        unsigned char lethal_cost_, neutral_cost_;
        int cells_visited_;
        float factor_;
        PotentialCalculator* p_calc_;

```