# Color System Migration Guide

## Overview

This guide will help you migrate from hardcoded colors throughout your components to a centralized, maintainable color system.

## What We've Built

### 1. Centralized Color Constants (`lib/constants/colors.ts`)
- **Brand Colors**: Aether brand colors (#0066FF, #7F00FF, etc.)
- **Semantic Colors**: Success, warning, error, info, neutral color schemes
- **Status Colors**: Document, booking, and event status color schemes
- **Component Colors**: Button, card, and icon color schemes
- **Utility Functions**: Helper functions to create color combinations

### 2. Enhanced UI Components
- **StatusBadge**: Uses centralized status colors
- **Brand Buttons**: Consistent button styling with brand colors
- **Color Hooks**: React hooks for easy color access

### 3. Color Hooks (`lib/hooks/use-colors.ts`)
- **useColors()**: Main hook for accessing all color systems
- **useStatusColors()**: Hook for status-specific colors
- **useSemanticColors()**: Hook for semantic color schemes

## Migration Steps

### Step 1: Replace Hardcoded Colors in Data Objects

**Before (Hardcoded):**
```tsx
const stats = [
  {
    title: "Active Bookings",
    color: "bg-blue-50 text-blue-600",  // ❌ Hardcoded
    bgColor: "bg-blue-500",
  },
  {
    title: "Total Earnings", 
    color: "bg-green-50 text-green-600", // ❌ Hardcoded
    bgColor: "bg-green-500",
  }
];
```

**After (Centralized):**
```tsx
const useStatsData = () => {
  const { semantic } = useColors();
  
  return [
    {
      title: "Active Bookings",
      color: `${semantic.info[50]} ${semantic.info.textLight}`,
      bgColor: semantic.info[500],
    },
    {
      title: "Total Earnings",
      color: `${semantic.success[50]} ${semantic.success.textLight}`,
      bgColor: semantic.success[500],
    }
  ];
};
```

### Step 2: Replace Inline Color Objects

**Before (Hardcoded):**
```tsx
// In calendar-helpers.ts
const colorClasses = {
  yellow: 'bg-yellow-100 text-yellow-800 border-yellow-200',
  green: 'bg-green-100 text-green-800 border-green-200',
  red: 'bg-red-100 text-red-800 border-red-200',
  // ... more hardcoded colors
}
```

**After (Centralized):**
```tsx
import { STATUS_COLORS } from '@/lib/constants';

export function getBookingBadgeClass(booking: IBooking): string {
  const status = booking.status.toLowerCase();
  const scheme = STATUS_COLORS.booking[status as keyof typeof STATUS_COLORS.booking];
  
  if (scheme) {
    return `${scheme.bg} ${scheme.text} ${scheme.border}`;
  }
  
  return `${STATUS_COLORS.booking.pending.bg} ${STATUS_COLORS.booking.pending.text} ${STATUS_COLORS.booking.pending.border}`;
}
```

### Step 3: Replace Component Color Props

**Before (Hardcoded):**
```tsx
<Badge className="bg-red-100 text-red-800 border-red-200">
  Cancelled
</Badge>
```

**After (Centralized):**
```tsx
import { StatusBadge } from '@/components/ui/status-badge';

<StatusBadge status="cancelled" type="booking">
  Cancelled
</StatusBadge>
```

### Step 4: Replace Button Color Classes

**Before (Hardcoded):**
```tsx
<Button className="bg-blue-600 text-white hover:bg-blue-700">
  Primary Action
</Button>
```

**After (Centralized):**
```tsx
import { BrandButton } from '@/components/ui/brand-button';

<BrandButton variant="primary">
  Primary Action
</BrandButton>
```

## Migration Examples by Component Type

### Dashboard Stats Cards

**Before:**
```tsx
const stats = [
  {
    title: "Active Bookings",
    color: "bg-blue-50 text-blue-600",
    bgColor: "bg-blue-500",
  }
];
```

**After:**
```tsx
const useStatsData = () => {
  const { semantic } = useColors();
  
  return [
    {
      title: "Active Bookings",
      color: `${semantic.info[50]} ${semantic.info.textLight}`,
      bgColor: semantic.info[500],
    }
  ];
};
```

### Status Badges

**Before:**
```tsx
<span className="bg-green-100 text-green-800 border-green-200">
  Approved
</span>
```

**After:**
```tsx
<StatusBadge status="approved" type="document">
  Approved
</StatusBadge>
```

### Event Color Coding

**Before:**
```tsx
const eventBulletVariants = {
  blue: 'bg-blue-600 dark:bg-blue-500',
  green: 'bg-green-600 dark:bg-green-500',
  red: 'bg-red-600 dark:bg-red-500',
  // ... more hardcoded colors
}
```

**After:**
```tsx
import { STATUS_COLORS } from '@/lib/constants';

const eventBulletVariants = {
  blue: `${STATUS_COLORS.booking.completed.dot} dark:${STATUS_COLORS.booking.completed.dot}`,
  green: `${STATUS_COLORS.booking.confirmed.dot} dark:${STATUS_COLORS.booking.confirmed.dot}`,
  red: `${STATUS_COLORS.event.blocked.dot} dark:${STATUS_COLORS.event.blocked.dot}`,
  // ... using centralized colors
}
```

## Benefits of Migration

### 1. **Consistency**
- All components use the same color values
- No more mismatched shades of blue/green/etc.
- Unified visual language across the app

### 2. **Maintainability**
- Change colors in one place, update everywhere
- Easy to implement dark mode changes
- Simple to add new color schemes

### 3. **Developer Experience**
- IntelliSense support for color names
- Type safety prevents typos
- Clear naming conventions

### 4. **Performance**
- Colors are memoized in hooks
- No runtime color string concatenation
- Optimized re-renders

## Common Migration Patterns

### Pattern 1: Data Objects with Colors
```tsx
// ❌ Don't do this
const data = [
  { color: "bg-blue-100 text-blue-600" }
];

// ✅ Do this instead
const useData = () => {
  const { semantic } = useColors();
  return [
    { color: `${semantic.info[100]} ${semantic.info.textLight}` }
  ];
};
```

### Pattern 2: Conditional Color Classes
```tsx
// ❌ Don't do this
const getColorClass = (status) => {
  if (status === 'approved') return 'bg-green-100 text-green-800';
  if (status === 'pending') return 'bg-yellow-100 text-yellow-800';
  return 'bg-gray-100 text-gray-800';
};

// ✅ Do this instead
import { getStatusColorScheme } from '@/lib/constants';

const getColorClass = (status) => {
  const scheme = getStatusColorScheme(status, 'document');
  return `${scheme.bg} ${scheme.text}`;
};
```

### Pattern 3: Component Color Props
```tsx
// ❌ Don't do this
<Component 
  bgColor="bg-blue-500"
  textColor="text-white"
  borderColor="border-blue-600"
/>

// ✅ Do this instead
<Component 
  colorScheme="info"  // Uses semantic color scheme
/>
```

## Testing Your Migration

### 1. **Visual Regression Testing**
- Compare before/after screenshots
- Ensure no color changes occurred
- Check dark mode compatibility

### 2. **Type Safety**
- Verify TypeScript compilation
- Check for missing color constants
- Ensure proper imports

### 3. **Performance Testing**
- Monitor bundle size changes
- Check for unnecessary re-renders
- Verify hook memoization

## Troubleshooting

### Common Issues

**Issue**: Colors not updating after migration
**Solution**: Ensure you're using the hook correctly and importing from the right location

**Issue**: TypeScript errors about missing colors
**Solution**: Check that all color constants are properly exported from the index file

**Issue**: Performance degradation
**Solution**: Verify that hooks are properly memoized and not causing unnecessary re-renders

### Getting Help

1. Check the color constants file for available options
2. Use the `useColors()` hook for easy access
3. Refer to the StatusBadge component as a reference implementation
4. Check the TypeScript types for proper usage

## Next Steps

After completing the migration:

1. **Audit**: Review all components for remaining hardcoded colors
2. **Document**: Update component documentation with new color usage
3. **Train**: Share the new color system with your team
4. **Extend**: Add new color schemes as needed

## Conclusion

This migration will significantly improve your codebase's maintainability and consistency. The centralized color system makes it easy to maintain a cohesive design language while providing developers with a powerful and intuitive API for styling components.
