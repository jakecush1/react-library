# react-library

reduce()
  // reduce() takes a callback function and an initial value (0)
  const totalPrice = items.reduce((accumulator, currentItem) => {
    return accumulator + currentItem.price;
  }, 0);

function getCoverImage(target: DFTargets): CoverImage | undefined {
  // Both of these are optional — a TOI with no radar tracks (or no camera
  // frames) has nothing to pick between.
  const closest = timeWhenUSVClosestToRadar(target);
  const imageList = target.images ?? [];
  const targetTimeMS = new Date(closest?.sample.timestamp ?? '').getTime();
  if (!closest || !Number.isFinite(targetTimeMS) || !imageList.length) {
    console.log('No closest approach or images found for this TOI.');
    return undefined;
  }

  const closestImage = imageList.reduce<{ image: ImageCapture; difference: number } | null>(
    (closestSoFar, image) => {
      const currentImageTimeMS = new Date(image.timestamp ?? '').getTime();
      const difference = Math.abs(currentImageTimeMS - targetTimeMS);
      // NaN for an image with no parsable timestamp — it can never win, and
      // letting it seed the accumulator would freeze every later comparison.
      if (!Number.isFinite(difference)) return closestSoFar;
      if (closestSoFar === null || difference < closestSoFar.difference)
        return { image, difference };
      // Every branch has to hand the accumulator back, or the next iteration
      // reads `.difference` off undefined.
      return closestSoFar;
    },
    null
  );
